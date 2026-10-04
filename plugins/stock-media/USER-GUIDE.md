# stock-media — User & Integration Guide

How to connect the **Stock Media MCP server** to Claude or BeX and use it to find royalty-free
images, video, music, and sound effects. End-user guide; internals live in [`CLAUDE.md`](./CLAUDE.md)
and [`DOCUMENTATION.md`](./DOCUMENTATION.md).

> This is a **stateless, read-only wrapper** over four stock-media providers (Pexels, Pixabay,
> Jamendo, Freesound). It stores nothing. The agent supplies a search; the server queries the chosen
> provider with your key and returns normalised results whose `url` is a hotlinkable media file.

## 1. What this server is (and is not)

| It does | It does not |
|---|---|
| Search stock images, video, music, and SFX by keyword | Host or store any media (URLs point at the provider CDNs) |
| Normalise four providers into one result shape | Edit, transcode, or watermark media |
| Return hotlinkable `url`s ready for a downstream tool | Guarantee a specific asset is cleared for your exact use — check the licence |
| Carry each item's licence + a ready-made attribution | Auto-credit for you — you display the attribution |
| Report which providers are configured | Bill you — the underlying provider free tiers apply |

Division of labour: **the agent** chooses the query, provider, and which result to use; **the
server** makes deterministic, typed provider calls and normalises the output.

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://stockmcp001.besca.app/mcp` |
| **Service** | `stock-media-mcp-server` (`-staging` / `-prod`) |
| **Transport** | MCP over Streamable HTTP (JSON-RPC 2.0) |
| **Inbound auth** | `Bearer <STOCKMEDIA_MCP_KEY>` on `/mcp` (enforced when set) |
| **Upstream creds** | One key per provider (`PIXABAY_API_KEY`, `PEXELS_API_KEY`, `FREESOUND_API_KEY`, `JAMENDO_CLIENT_ID`); each overridable per request via `X-<Provider>-Key` |
| **Health** | `GET /health` (open) — returns `version`, `auth`, and `providers` config map |
| **Tools** | 5, prefixed `stockmedia_` |
| **State** | none — stateless, read-only, zero retention |
| **Wraps** | Pexels, Pixabay, Jamendo, Freesound |

## 3. Critical: one inbound key, four provider keys

- **Inbound** `STOCKMEDIA_MCP_KEY` gates who may call this server. Set it in production.
- **Per provider** a separate free key/credential — get them here:
  [Pexels](https://www.pexels.com/api/) · [Pixabay](https://pixabay.com/api/docs/) ·
  [Jamendo](https://devportal.jamendo.com/) · [Freesound](https://freesound.org/apiv2/apply/).
  Set each as a Worker secret, or send it per request as `X-Pexels-Key` / `X-Pixabay-Key` /
  `X-Freesound-Key` / `X-Jamendo-Client-Id`.
- **You don't need all four.** A provider without a key just reports itself unconfigured; the
  configured ones work. `stockmedia_providers_info` shows the current state.

## 4. Setup — pick your integration path

### 4.1 Inbound key

```bash
cd servers/stock-media
npx wrangler secret put STOCKMEDIA_MCP_KEY --env production
```

### 4.2 Provider keys

```bash
npx wrangler secret put PEXELS_API_KEY    --env production
npx wrangler secret put PIXABAY_API_KEY   --env production
npx wrangler secret put JAMENDO_CLIENT_ID --env production
npx wrangler secret put FREESOUND_API_KEY --env production
```

### 4.3 As a Claude plugin

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install stock-media
```

Supply the inbound Bearer key when prompted. If you use per-request provider keys instead of Worker
secrets, add the `X-<Provider>-Key` headers on the connection (see below).

### 4.4 As a raw MCP endpoint

```json
{
  "mcpServers": {
    "stock-media": {
      "type": "http",
      "url": "https://stockmcp001.besca.app/mcp",
      "headers": {
        "Authorization": "Bearer <STOCKMEDIA_MCP_KEY>",
        "X-Pexels-Key": "<optional per-request override>"
      }
    }
  }
}
```

Header-less clients can use `https://stockmcp001.besca.app/mcp/k/<inbound-key>` (dedicated key).

### 4.5 In BeX Mind (OpCode tool step)

```jsonc
{
  "connection_name": "Stock Media",
  "server_url": "https://stockmcp001.besca.app/mcp",
  "transport": "streamable_http",
  "timeout_ms": 30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" },
  "headers": { "X-Pexels-Key": "<optional>", "X-Jamendo-Client-Id": "<optional>" }
}
```

Tool step + OEL read:

```json
{
  "id": "find_broll", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "<connection_id>", "tool_name": "stockmedia_video_search" },
  "inputs": { "query": "@input.topic", "per_page": 5 }
}
```

`@find_broll.output.items` is the array; `@find_broll.output.items.0.url` is the first clip's file.

### 4.6 In BeX Ops (source connector)

```
POST /api/v1/bexo/config/source/connect
{ "source_type": "mcp", "url": "https://stockmcp001.besca.app/mcp" }
```

### 4.7 Verify

```bash
curl -s https://stockmcp001.besca.app/health          # providers config map
curl -s -X POST https://stockmcp001.besca.app/mcp \
  -H "Authorization: Bearer <STOCKMEDIA_MCP_KEY>" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"stockmedia_image_search","arguments":{"query":"modern office","per_page":3}}}'
```

## 5. The agent workflow — how to drive it

```
 user intent ("footage of a city at night, and calm background music")
      │
      ├─ stockmedia_video_search(query="city night timelapse")  → items[].url (MP4)
      ├─ stockmedia_image_search(query="city skyline night")     → items[].url (JPG)
      └─ stockmedia_music_search(tags="calm ambient")            → items[].url (MP3) + attribution
      │
      ▼  hand each chosen url to the downstream consumer (e.g. Synthesia asset upload)
```

**Golden rules**

1. **`url` is ready to use** — hotlinkable; pass it to the next tool as-is.
2. **Surface the licence.** Pexels/Pixabay: no attribution needed. Jamendo/Freesound: Creative
   Commons — display the item's `attribution` and check `license_url`.
3. **Right tool for the job:** images → image_search; b-roll → video_search; soundtrack →
   music_search (Jamendo); effect/sting → sfx_search (Freesound).
4. **"not configured"?** Call `stockmedia_providers_info`; use a configured provider or add the key.

## 6. Reading tool results

Every tool returns `structuredContent` + a text copy. Envelope:
`{ provider, media_type, query, total, item_count, items[], has_more }`. Bind fields directly, e.g.
`@find.output.items.0.url`, `@find.output.items.0.attribution`.

## 7. Error handling

| Situation | What you get | Agent should |
|---|---|---|
| Missing required arg (e.g. `query`) | JSON-RPC `-32602` | Fix arguments |
| Unknown tool | JSON-RPC `-32601` | Check the tool name |
| Bad/missing inbound key | HTTP `401` | Fix the `Authorization` Bearer |
| Provider not configured | `isError:true`, "… is not configured" | Add the key or switch provider |
| Bad provider key | `isError:true`, "… rejected the credential (401)" | Use a valid key |
| Rate limited | `isError:true`, "… rate limit hit (429)" | Retry later |

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| All providers `false` in `/health` | No provider secrets set and no `X-<Provider>-Key` headers sent. |
| Music search returns nothing | Try `tags` (mood/genre) instead of/with `query`; widen terms. |
| SFX `download_url` is null | By design — the `url` MP3 preview is hotlinkable; full files need Freesound OAuth. |
| Pixabay results feel limited | Some large-size URLs need Pixabay full-API approval; `url` uses the always-available large image. |
| Attribution unclear | Use the item's ready-made `attribution` string and `license_url`. |

## Appendix — Tool quick reference

| Tool | Provider(s) | Purpose |
|---|---|---|
| `stockmedia_image_search` | Pexels / Pixabay | Search stock images. |
| `stockmedia_video_search` | Pexels / Pixabay | Search stock video clips. |
| `stockmedia_music_search` | Jamendo | Search royalty-free music tracks. |
| `stockmedia_sfx_search` | Freesound | Search sound effects & samples. |
| `stockmedia_providers_info` | — | List providers, config state, and licences. |
