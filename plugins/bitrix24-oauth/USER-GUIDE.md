# bitrix24-oauth — User & Integration Guide

How to connect the **multi-user Bitrix24 Disk** MCP server to Claude or BeX so that **each
user sees their own Bitrix24 drive** — the Google Drive / OneDrive / Dropbox model. Internals
are in [`CLAUDE.md`](./CLAUDE.md); full tool I/O in [`DOCUMENTATION.md`](./DOCUMENTATION.md).
For a single shared **company drive** instead, use the sibling [`bitrix24`](../bitrix24) server.

> **Stateful, per-user.** Each end user logs in once through a browser OAuth flow; the server
> keeps custody of their Bitrix24 tokens (encrypted, in a per-email Durable Object) and
> refreshes them. Tool calls carry only an `email` (or a per-user API key that encodes it) —
> never Bitrix credentials — and every Disk call runs **as that user**.

## 1. What this server is (and is not)

| It does | It does not |
|---|---|
| Let each user reach **their own** Bitrix24 Disk with their own permissions | Share one service-account across everyone (that's the [webhook](../bitrix24) server) |
| Hold + auto-refresh per-user OAuth tokens server-side | Put Bitrix tokens in tool arguments |
| Expose the same 18 `bitrix_*` Disk tools | Serve more than one Bitrix portal per deployment |
| Return `login_required` with a `login_url` for new users | Log a user in without their browser consent |

## 2. Quick facts

| | |
|---|---|
| Endpoint | `https://bitrix24-oauth.besca.app/mcp` |
| Login | `https://bitrix24-oauth.besca.app/connect?email=you@company.com` |
| Service | `bitrix24-oauth-mcp-server` (Cloudflare Worker + per-email Durable Objects) |
| Transport | MCP over Streamable HTTP (JSON-RPC 2.0) |
| Inbound auth | per-user API key `base64url(email).secret` (from `/connect`), or `BITRIX_API_KEY` master + `email` |
| Upstream creds | per-user Bitrix OAuth token, held/refreshed server-side (never a tool input) |
| Health | `GET /health` (open) → `status, version, auth, portal, configured` |
| Tools | 18, prefix `bitrix_*`, plus an injected `email` |
| State | per-email `BitrixConnection` Durable Object (AES-GCM-encrypted refresh token) |
| Scope | **one deployment per Bitrix24 portal** |

## 3. Critical: the identity model

- Every tool takes an **`email`**. With a **per-user key** it is injected from the key — don't
  pass it, and the key can only reach that user's drive. With the **master key** you pass `email`.
- A new user's first call returns, as normal `structuredContent`, **not an error**:
  `{ "status": "login_required", "login_url": "…/connect?email=…" }`. Surface that URL.
- Re-connecting rotates the per-user key (the old one stops working).

## 4. Setup — pick your integration path

### 4.1 Register the Bitrix24 local app (server owner, once per portal)

In Bitrix24 → **Developer resources → Other → Local application** (type *server-side*):
- Grant scopes **`disk`** (Drive) and **`user`** (identity).
- Set the redirect/handler URL to `https://bitrix24-oauth.besca.app/redirect`.
- Copy the **Application ID** (`client_id`) and **Application key** (`client_secret`).

### 4.2 Deploy + secrets

```bash
cd servers/bitrix24-oauth && npm install && npm run build
# set BITRIX_PORTAL (e.g. mycompany.bitrix24.com) in wrangler.toml [env.production.vars]
npx wrangler secret put BITRIX_CLIENT_ID     --env production
npx wrangler secret put BITRIX_CLIENT_SECRET --env production
npx wrangler secret put TOKEN_ENC_KEY        --env production   # openssl rand -base64 32
npx wrangler secret put BITRIX_API_KEY       --env production   # optional master bearer(s)
npx wrangler deploy --env production
curl -s https://bitrix24-oauth.besca.app/health   # expect "configured": true
```

### 4.3 Each user connects (once)

Open `https://bitrix24-oauth.besca.app/connect?email=you@company.com`, authorize on the
Bitrix24 portal, and **save the per-user API key** shown once.

### 4.4 As a Claude plugin

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install bitrix24-oauth
```

Use the per-user key as the MCP `Authorization: Bearer <key>` header.

### 4.5 As a raw MCP endpoint

```json
{
  "mcpServers": {
    "bitrix24-oauth": {
      "type": "http",
      "url": "https://bitrix24-oauth.besca.app/mcp",
      "headers": { "Authorization": "Bearer <PER_USER_KEY>" }
    }
  }
}
```

### 4.6 In BeX Mind / BeX Ops

Register an MCP connection to the endpoint. For **master** use, set `auth.type:"bearer"` to a
`BITRIX_API_KEY` value and pass `email` on each tool step's inputs; handle a `login_required`
output by routing the user to `login_url`. For **per-user** use, store each user's per-user key.

### 4.7 Verify

```bash
curl -s -X POST https://bitrix24-oauth.besca.app/mcp \
  -H "Authorization: Bearer <PER_USER_KEY>" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"bitrix_storage_list","arguments":{}}}'
```

## 5. The agent workflow — how to drive it

```
 call any tool ──► login_required? ──yes──► show login_url ──► user authorizes ──► per-user key
        │                 │no
        ▼                 ▼
 bitrix_storage_list → bitrix_storage_children → bitrix_folder_children → upload / download / share
```

**Golden rules**

1. Treat `login_required` as a normal branch — surface `login_url`, don't call it an error.
2. With a per-user key, never send `email` (a mismatched `email` is rejected).
3. The **company drive** is the `ENTITY_TYPE == "common"` storage; the user also has their own.
4. Upload/download carry bytes as **base64**; rename keeps the extension; delete = trash by default.
5. Public links (`bitrix_*_public_link`) require external links enabled on the portal.

## 6. Reading tool results

Object results are `structuredContent` (with a `text` copy): `bitrix_file_upload` →
`…output.file.ID` / `.DOWNLOAD_URL`; `bitrix_*_children` → `…output.items[]`;
`bitrix_file_download` → `{ name, size, content_base64 }`; `login_required` →
`{ status, login_url }`.

## 7. Error handling

| Situation | What you get | Agent should |
|---|---|---|
| User not connected | `structuredContent.status == "login_required"` | send them to `login_url` |
| Insufficient Bitrix permission | `isError:true`, `ACCESS_DENIED` | expected per-user; nothing to fix server-side |
| Token expired mid-call (rare) | `isError:true`, `expired_token` | retry once (server refreshes proactively) |
| Missing `email` / required arg | `-32602` | supply it |
| Unknown tool | `-32601` | fix the tool name |
| Bad inbound key | HTTP `401` | fix the Bearer key |

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `/health` `configured:false` | Missing `BITRIX_PORTAL`/`BITRIX_CLIENT_ID`/`BITRIX_CLIENT_SECRET`/`TOKEN_ENC_KEY`. |
| `/connect` → "logged in as X but this connection is for Y" | The user signed into a different Bitrix account than the `email` they claimed. |
| Login page → `invalid_grant` | The code expired (~30s) or client creds are wrong. Retry; re-check secrets. |
| Every user immediately `login_required` again | `TOKEN_ENC_KEY` changed (old refresh tokens undecryptable) — users must re-connect. |
| `could not determine the signed-in user email` | The app lacks the `user` scope — add it and re-connect. |

## Appendix — Tool quick reference

Same 18 tools as the [webhook server](../bitrix24/USER-GUIDE.md#appendix--tool-quick-reference),
each additionally taking `email` (auto-injected with a per-user key):

**Storage** `bitrix_storage_list` · `bitrix_storage_get` · `bitrix_storage_children`
**Folder** `bitrix_folder_children` · `bitrix_folder_get` · `bitrix_folder_create` · `bitrix_folder_public_link` · `bitrix_folder_delete`
**File** `bitrix_file_get` · `bitrix_file_upload` · `bitrix_file_download` · `bitrix_file_public_link` · `bitrix_file_upload_version` · `bitrix_file_rename` · `bitrix_file_move` · `bitrix_file_copy` · `bitrix_file_delete`
**Generic** `bitrix_rest_call`
