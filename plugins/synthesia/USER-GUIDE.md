# synthesia — User & Integration Guide

How to connect the **Synthesia MCP server** to Claude or BeX and drive it to generate AI videos.
This is the end-user guide; for internals see [`CLAUDE.md`](./CLAUDE.md) and
[`DOCUMENTATION.md`](./DOCUMENTATION.md).

> This is a **stateless wrapper** over the Synthesia video API. It stores nothing — every video and
> template lives in your Synthesia workspace. The agent supplies the request (script, template id,
> variables); the server signs it with your workspace key and returns Synthesia's response. Video
> rendering is **asynchronous**: you create, then poll for completion.

## 1. What this server is (and is not)

| It does | It does not |
|---|---|
| Create videos from a script (avatar scenes) or a published template | Render synchronously — a create returns `in_progress`; you poll for the result |
| Poll render status and return the finished download URL | Host or store the video — the download URL points at Synthesia |
| List / retrieve / update / delete videos | Edit a video's scenes after creation (re-create instead) |
| List templates and read their variables | Build or publish templates (do that in the Synthesia UI) |
| Upload image/video assets from a URL → asset id | Accept raw file uploads as tool arguments (pass a URL) |
| Report the workspace credit balance | Decide for you whether to spend credits (you confirm `test:false`) |

Division of labour: **the agent** decides what video to make and when to spend credits; **the
server** makes deterministic, typed Synthesia API calls and maps failures to closed outcomes.

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://synthmcp001.besca.app/mcp` |
| **Service** | `synthesia-mcp-server` (`-staging` / `-prod`) |
| **Transport** | MCP over Streamable HTTP (JSON-RPC 2.0) |
| **Inbound auth** | `Bearer <SYNTHESIA_MCP_KEY>` on `/mcp` (enforced when the secret is set) |
| **Upstream creds** | Synthesia workspace key — per-request `X-Synthesia-Key` header, or the `SYNTHESIA_API_KEY` default secret |
| **Health** | `GET /health` (open) — returns `version`, `commit`, `auth`, tool count |
| **Tools** | 10, prefixed `synthesia_` |
| **State** | none — stateless, zero retention |
| **Version** | `package.json` `version`, surfaced at `/health` (see [VERSIONING.md](../../docs/VERSIONING.md)) |
| **Wraps** | Synthesia API — `api.synthesia.io/v2`, `upload.api.synthesia.io`, `developers.synthesia.io` |

## 3. Critical: two credentials + the free-video guard

- **Inbound** `SYNTHESIA_MCP_KEY` — gates who may call this server. Set it in production.
- **Upstream** Synthesia workspace key — what the server calls Synthesia with. Get it from the
  Synthesia dashboard (**Settings → Integrations → API**). Supply it either as the server's
  `SYNTHESIA_API_KEY` default (single workspace) **or** per request via an `X-Synthesia-Key` header
  (many workspaces from one deployment). It is **never** a tool argument.
- **`test` defaults to `true`.** A test render is free and watermarked. A production video costs
  credits — only pass `test:false` deliberately.

## 4. Setup — pick your integration path

### 4.1 Set / rotate the inbound key

```bash
cd servers/synthesia
npx wrangler secret put SYNTHESIA_MCP_KEY --env production
# rotation / per-client: comma-separate several keys in the one secret value
```

### 4.2 Provide the upstream Synthesia key

Single-workspace default:

```bash
npx wrangler secret put SYNTHESIA_API_KEY --env production
```

Multi-workspace: leave `SYNTHESIA_API_KEY` unset (or as a fallback) and send each workspace's key on
its connection as an `X-Synthesia-Key` header (see the BeX and raw-MCP blocks below).

### 4.3 As a Claude plugin

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install synthesia
```

The plugin points at `https://synthmcp001.besca.app/mcp`. Supply the inbound Bearer key when your
client prompts for the server's auth; put your Synthesia workspace key on the connection as the
`X-Synthesia-Key` header (or rely on the server default).

### 4.4 As a raw MCP endpoint

```json
{
  "mcpServers": {
    "synthesia": {
      "type": "http",
      "url": "https://synthmcp001.besca.app/mcp",
      "headers": {
        "Authorization": "Bearer <SYNTHESIA_MCP_KEY>",
        "X-Synthesia-Key": "<your Synthesia workspace API key>"
      }
    }
  }
}
```

Header-less clients (e.g. some Claude.ai/Cowork custom-connector dialogs) can use the URL-key route
`https://synthmcp001.besca.app/mcp/k/<inbound-key>` — issue a **dedicated** inbound key for it.

### 4.5 In BeX Mind (OpCode tool step)

Register an L1 MCP connection (non-secret config in Redis; the inbound key in Vault):

```jsonc
{
  "connection_name": "Synthesia",
  "server_url": "https://synthmcp001.besca.app/mcp",
  "transport": "streamable_http",
  "timeout_ms": 30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" },
  "headers": { "X-Synthesia-Key": "<workspace key, or omit to use the server default>" }
}
```

A tool step, then read the result via OEL:

```json
{
  "id": "make_video", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "<connection_id>", "tool_name": "synthesia_video_create_from_template" },
  "inputs": { "templateId": "@input.template_id", "templateData": "@input.vars", "test": true }
}
```

`@make_video.output.id` → feed into a later `synthesia_video_get` step to poll for `@….output.download`.

### 4.6 In BeX Ops (source connector)

```
POST /api/v1/bexo/config/source/connect
{ "source_type": "mcp", "url": "https://synthmcp001.besca.app/mcp" }
```

BeX runs `tools/list` and drafts one Capability per tool. Provide the inbound Bearer and the
`X-Synthesia-Key` header on the source's auth/headers.

### 4.7 Verify setup

```bash
curl -s https://synthmcp001.besca.app/health
# {"status":"ok","server":"synthesia-mcp","version":"1.0.0",...,"tools":10,"tool_prefix":"synthesia_"}

curl -s -X POST https://synthmcp001.besca.app/mcp \
  -H "Authorization: Bearer <SYNTHESIA_MCP_KEY>" \
  -H "X-Synthesia-Key: <workspace key>" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"synthesia_billing_credits","arguments":{}}}'
```

## 5. The agent workflow — how to drive it

```
                      ┌─ synthesia_template_get ──┐  (template path: learn the variables)
 user intent ─────────┤                           ├──► build templateData
                      └─ (script path: pick avatar/background + scriptText)
                                   │
                                   ▼
   synthesia_video_create  /  synthesia_video_create_from_template   (test:true unless final)
                                   │  → { id, status:"in_progress" }
                                   ▼
             ┌────────────────────────────────────────────┐
             │  poll every ~20–30s:                        │
             │  synthesia_video_get(id) → status?          │
             │    in_progress → wait & repeat              │
             │    complete    → return download URL        │
             │    error/rejected → report failure          │
             └────────────────────────────────────────────┘
```

**Golden rules**

1. **A create is not a finished video.** It returns `in_progress`. Always poll
   `synthesia_video_get` until `complete` before promising a link.
2. **`test:true` is free; `test:false` spends credits.** Default to test unless the user has
   confirmed a final render. Check `synthesia_billing_credits` if balance is in doubt.
3. **Read a template's variables first.** `synthesia_template_get` tells you the exact `templateData`
   keys and whether each is text / image / video. Image/video take a URL or an asset id, not a file.
4. **Deletion is permanent.** Confirm the video id and intent before `synthesia_video_delete`.
5. **The workspace is the connection's credential**, never a tool argument. "No Synthesia API key
   available" means the connection lacks its `X-Synthesia-Key` / default key.

## 6. Reading tool results

Every tool returns `structuredContent` (typed JSON, for OEL/BeX field binding) and a `text` copy of
the same JSON. Address fields directly, e.g. `@make_video.output.status`,
`@poll.output.download`. A video record's always-present fields are `id` and `status`; `download`,
`duration`, and `thumbnail` appear once the render is `complete`.

## 7. Error handling

| Situation | What you get | Agent should |
|---|---|---|
| Missing required argument | JSON-RPC `-32602` (validation error) | Fix the arguments and retry |
| Unknown tool name | JSON-RPC `-32601` (not found) | Check the tool name |
| Bad / missing inbound key | HTTP `401` Unauthorized | Fix the `Authorization` Bearer |
| Missing workspace key | result `isError:true`, "No Synthesia API key available" | Add `X-Synthesia-Key` / set `SYNTHESIA_API_KEY` |
| Wrong workspace key / no access | result `isError:true`, "Synthesia API error (HTTP 401/403)" | Use a valid key with access |
| Unknown video/template id | result `isError:true`, "…(HTTP 404)" | Verify the id |
| Render failed | `synthesia_video_get` → `status:"error"` or `"rejected"` | Report the failure; re-create if appropriate |

Business failures are **closed outcomes** (`isError:true`), not transport exceptions.

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Video never leaves `in_progress` | Renders take minutes; keep polling. Very long jobs are normal for long scripts. |
| "No Synthesia API key available" | The connection has no `X-Synthesia-Key` and the server has no `SYNTHESIA_API_KEY`. |
| `HTTP 401` on `/mcp` | Inbound `SYNTHESIA_MCP_KEY` missing/wrong in the `Authorization` header. |
| `HTTP 401/403` from Synthesia | Upstream workspace key wrong, revoked, or lacks API access. |
| Video is watermarked | It was a `test` render. Re-create with `test:false` (spends credits). |
| `templateData` ignored / video wrong | Keys didn't match the template's variable names — check `synthesia_template_get`. |
| Asset upload fails | `source_url` unreachable, or `content_type` not one of the supported types. |

## Appendix — Tool quick reference

**Videos**

| Tool | Method | Purpose |
|---|---|---|
| `synthesia_video_create` | POST `/videos` | Create a scripted avatar video (async). |
| `synthesia_video_create_from_template` | POST `/videos/fromTemplate` | Create a video from a template + `templateData` (async). |
| `synthesia_video_get` | GET `/videos/{id}` | Retrieve status + download URL (the polling tool). |
| `synthesia_video_list` | GET `/videos` | List videos, paginated, `source`-filtered. |
| `synthesia_video_update` | PATCH `/videos/{id}` | Update title / description / visibility. |
| `synthesia_video_delete` | DELETE `/videos/{id}` | Permanently delete a video. |

**Templates**

| Tool | Method | Purpose |
|---|---|---|
| `synthesia_template_list` | GET `/templates` | List stock + workspace templates. |
| `synthesia_template_get` | GET `/templates/{id}` | Retrieve one template and its variables. |

**Assets & billing**

| Tool | Method | Purpose |
|---|---|---|
| `synthesia_asset_create` | POST `upload/assets` | Upload an image/video from a URL → asset id. |
| `synthesia_billing_credits` | GET `billing/credits` | Current billing period + credit balance. |
