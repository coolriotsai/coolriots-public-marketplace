# Dropbox MCP Server — User & Integration Guide

This guide covers **setting up the Dropbox connection**, **deploying the Worker**, and **registering
the server with BeX** (Mind OpCode tool step and Ops source connector). For per-tool I/O see
[`DOCUMENTATION.md`](./DOCUMENTATION.md); for a quick agent-facing tour see
[`skills/dropbox-overview/SKILL.md`](./skills/dropbox-overview/SKILL.md).

---

## 1. Why this server (and not the Dropbox beta MCP)

Dropbox ships a [beta MCP server](https://help.dropbox.com/integrations/connect-dropbox-mcp-server),
but it targets interactive desktop clients and a short-lived, user-driven OAuth session. BeX needs an
**always-on, unattended** endpoint: BeX Mind opens a fresh session per tool call with **no browser
re-auth**, and BeX Ops calls it machine-to-machine. This server meets that by holding a **non-expiring
Dropbox refresh token** and minting ~4h access tokens itself — a genuinely **persistent** connection
that survives until you revoke the app's access.

---

## 2. One-time Dropbox app setup

1. Go to <https://www.dropbox.com/developers/apps> → **Create app** → **Scoped access**.
2. Access type: **Full Dropbox** (whole account) or **App folder** (sandboxed to one folder).
3. On the app's **Permissions** tab enable the scopes you need, then **Submit**:
   - `account_info.read`
   - `files.metadata.read`, `files.content.read`, `files.content.write`
   - `sharing.read`, `sharing.write`
4. On **Settings**, copy the **App key** and **App secret**.
5. Mint the non-expiring refresh token:
   ```bash
   cd servers/dropbox
   npm install
   DROPBOX_APP_KEY=xxx DROPBOX_APP_SECRET=yyy npm run mint
   ```
   Open the printed URL, click **Allow**, paste the code back, and save the printed `refresh_token`.

> Set the scopes **before** minting — a refresh token only carries the scopes granted at authorize
> time. If you add scopes later, re-mint.

---

## 3. Deploy to Cloudflare Workers

```bash
cd servers/dropbox
npm run build
npx wrangler deploy --env staging        # reachable at *.workers.dev for verification

# secrets (production)
npx wrangler secret put DROPBOX_APP_KEY       --env production
npx wrangler secret put DROPBOX_APP_SECRET    --env production
npx wrangler secret put DROPBOX_REFRESH_TOKEN --env production   # from `npm run mint`
npx wrangler secret put DROPBOX_API_KEY       --env production   # inbound Bearer allowlist (comma-separated for rotation)

npx wrangler deploy --env production
curl -s https://dbxmcp001.besca.app/health
```

Set `DROPBOX_API_KEY` **before** binding the custom domain so the endpoint is never briefly open on
its public host. Verify end-to-end:

```bash
DROPBOX_API_KEY=<key> node scripts/smoke.mjs https://dbxmcp001.besca.app --live
```

---

## 4. Two credentials, never mixed up

| Direction | What | Where it lives |
|---|---|---|
| **Inbound** — who may call `/mcp` | `Authorization: Bearer <DROPBOX_API_KEY>` | Cloudflare secret; given to the BeX connection / Claude plugin |
| **Upstream** — how we reach Dropbox | app key + app secret + refresh token | Cloudflare secrets (single-account) **or** `X-Dropbox-*` headers (multi-tenant) |

Upstream creds are injected server-side and are **never tool arguments** (compliance §5–§6).

### Multi-tenant option
Leave the `DROPBOX_*` upstream secrets unset and have each BeX connection send its own account via
static custom headers: `X-Dropbox-App-Key`, `X-Dropbox-App-Secret`, `X-Dropbox-Refresh-Token` (or a
ready `X-Dropbox-Access-Token`). Each BeX org is then distinguished by its credential — the model the
compliance guide prescribes.

---

## 5. Register with BeX

### 5.1 BeX Mind — OpCode tool step
1. Register the server as an L1 MCP connection (bex-server CRUD or the Platform **MCP Builder**):
   - `server_url`: `https://dbxmcp001.besca.app/mcp`
   - `transport`: `streamable_http`
   - `auth`: `bearer`, `bearer_token_ref` → the Vault entry holding `DROPBOX_API_KEY`
   - `timeout_ms`: `30000` (raise toward 120000 for large uploads/downloads)
   - optional `headers`: the `X-Dropbox-*` values if using per-connection multi-tenant creds
2. Reference a tool in an opcode step:
   ```json
   {
     "id": "grab_report", "kind": "tool", "protocol": "mcp",
     "tool_ref": { "connection_id": "dropbox-mcp", "tool_name": "dropbox_download" },
     "inputs": { "path": "@input.file_path", "url_only": true }
   }
   ```
   Read outputs downstream via OEL, e.g. `@grab_report.output.link`.

### 5.2 BeX Ops — source connector
`POST /api/v1/bexo/config/source/connect { source_type:"mcp", url:"https://dbxmcp001.besca.app/mcp" }`.
BeX runs `tools/list` and drafts one Capability per tool (`operation_type:action`,
`risk_level:external_side_effect`). Put the inbound Bearer in the source's `auth[]`.

---

## 6. Conformance (mirrors BeX's 8 gated MCP cases)

| BeX case | Covered by |
|---|---|
| CONNECT-GOOD | `tools/list` → 18 valid capabilities (well-typed `inputSchema`) |
| CONNECT-BAD | unreachable URL → transport error / `MCP_CONNECT_FAILED` |
| INVOCATION-GOOD | `dropbox_whoami` etc. return `structuredContent` |
| TEXT-GOOD | text mirror parses to JSON (we always send both) |
| EXECUTE-LIVE-GOOD | `scripts/smoke.mjs <url> --live` drives a real call |
| ISERROR-BAD | Dropbox failure → `isError:true` (closed), not an exception |
| NOTFOUND-BAD | unknown tool → JSON-RPC `-32601` |
| UNAUTH-BAD | missing/wrong inbound Bearer → HTTP `401` |

Run the offline + local transport checks any time:
```bash
npm run build
node scripts/smoke.mjs                       # offline registry
npm run worker:dev &
node scripts/smoke.mjs http://127.0.0.1:8787 # live transport (protocol paths)
```

---

## 7. Operational notes

- **Persistent by design:** the refresh token doesn't expire; access tokens are re-minted and cached
  per isolate. If you ever see `invalid_grant`, the app's access was revoked — re-run `npm run mint`
  and update `DROPBOX_REFRESH_TOKEN`.
- **Deletes are soft** (recoverable); files keep revisions (`dropbox_list_revisions` + `dropbox_restore`).
- **Large files:** single-request upload caps at ~150 MB; use `url_only` downloads and the
  upload-session flow (via `dropbox_rpc_call`) beyond that. Tune `DROPBOX_MAX_UPLOAD_MB` for the inline cap.
- **Paid-plan features:** shared-link password/expiry/team-audience require Dropbox Professional/Business.
- **AI tools (`dropbox_get_transcript` / `dropbox_get_markdown`):** these are Dropbox's own AI features,
  which live only in Dropbox's official MCP server (`mcp.dropbox.com`), not the public API. This server
  bridges to them using an access token minted from your refresh token, so they run unattended like the
  rest of the server. They are **async** — a call may return an `async_job_id` (status `in_progress`);
  the server polls to completion within `DROPBOX_DASH_WAIT_MS` (default 20 s), otherwise call the tool
  again with just `async_job_id`. They require the Dropbox app scopes that back the feature (proven to
  work with the standard `files.content.read` set) present on the refresh token — if you see an
  `HTTP 401/403 rejected the token` error, re-mint the refresh token after enabling the needed scopes.
  Because they depend on Dropbox's beta MCP, treat them as best-effort vs. the public-API tools.

Maintained by **Cool Riots Pte. Ltd.** — proprietary.
