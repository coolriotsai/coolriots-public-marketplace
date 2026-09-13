# bitrix24 — User & Integration Guide

How to connect the **Bitrix24 Disk** MCP server to Claude or BeX and drive it — list the
company drive, upload and download files, and reach the rest of the Bitrix24 API. This is
the end-user guide; internals are in [`CLAUDE.md`](./CLAUDE.md), full tool I/O in
[`DOCUMENTATION.md`](./DOCUMENTATION.md).

> **Stateless wrapper.** The server stores nothing. It calls Bitrix24 through an **inbound
> webhook** (the upstream credential, held as a Worker secret or sent per-request as a
> header) and returns structured JSON. The agent supplies file IDs and byte content
> (base64); the server makes the deterministic Disk calls.

## 1. What this server is (and is not)

| It does | It does not |
|---|---|
| Wrap the Bitrix24 **Disk** module — storages, folders, files (upload/download/rename/move/copy/versions/trash) | Store your files, tokens, or any state |
| Reach **any** Bitrix24 REST method via `bitrix_rest_call` (CRM, tasks, users, …) | Hold a Bitrix login — it uses your **inbound webhook**, and runs as that webhook's user |
| Move file bytes as **base64** in/out | Do OCR, previews, or content transformation |
| Return typed `structuredContent` for OEL binding | Decide *which* file/folder you mean — you pass the ID |

Division of labour: the **agent** decides intent and picks IDs; the **server** performs the
exact Bitrix24 call and maps errors to the MCP contract.

## 2. Quick facts

| | |
|---|---|
| Endpoint | `https://btrxmcp001.besca.app/mcp` |
| Service | `bitrix24-mcp-server` (Cloudflare Worker) |
| Transport | MCP over Streamable HTTP (JSON-RPC 2.0) |
| Inbound auth | `Authorization: Bearer <BITRIX_API_KEY>` (comma-separated allowlist; open only if unset) |
| Upstream creds | Bitrix24 inbound webhook — secret `BITRIX_WEBHOOK_URL`, or per-request `X-Bitrix-Webhook` header |
| Health | `GET /health` (open) → `status, version, auth, webhook, time` |
| Tools | 18, prefix `bitrix_*` |
| State | Stateless — no KV/D1/R2 |
| Version | from `/health` `version` (see [VERSIONING.md](../../docs/VERSIONING.md)) |
| Wraps | Bitrix24 REST — Disk module + generic passthrough |

## 3. Critical: two different credentials

Don't confuse them:

1. **`BITRIX_API_KEY`** — *inbound*. Gates who may call this MCP server. You issue it; the
   Claude plugin / BeX connection sends it as `Authorization: Bearer …`.
2. **`BITRIX_WEBHOOK_URL`** — *upstream*. A Bitrix24 **inbound webhook**
   (`https://YOURCO.bitrix24.com/rest/<user_id>/<code>/`) that authenticates the server to
   *Bitrix24*. It is a secret and **never a tool argument**. Every Disk call runs as that
   webhook's user with that user's permissions.

To create the webhook: in Bitrix24 → **Developer resources → Other → Inbound webhook**,
tick the **Drive (`disk`)** scope (add `crm`, `task`, `user`, … if you'll use
`bitrix_rest_call` for those), save, and copy the URL (keep the trailing slash).

## 4. Setup — pick your integration path

### 4.1 Set the inbound key + upstream webhook (server owner, once)

```bash
cd servers/bitrix24 && npm install && npm run build
npx wrangler deploy --env staging
npx wrangler secret put BITRIX_WEBHOOK_URL --env production   # paste your Bitrix24 webhook URL
npx wrangler secret put BITRIX_API_KEY     --env production   # e.g. a long random string; comma-separate to rotate
npx wrangler deploy --env production
```

Rotate the inbound key by re-running `wrangler secret put BITRIX_API_KEY` with a
comma-separated list (old,new), updating clients, then dropping the old value.

For **multi-portal** use, leave `BITRIX_WEBHOOK_URL` unset and have each connection send
its own `X-Bitrix-Webhook` header instead.

### 4.2 As a Claude plugin

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install bitrix24
```

Supply `BITRIX_API_KEY` via the plugin's MCP `headers` when prompted. Then just ask —
e.g. *"upload this PDF to the Contracts folder on the company drive"*.

### 4.3 As a raw MCP endpoint

```json
{
  "mcpServers": {
    "bitrix24": {
      "type": "http",
      "url": "https://btrxmcp001.besca.app/mcp",
      "headers": { "Authorization": "Bearer <YOUR_BITRIX_API_KEY>" }
    }
  }
}
```

### 4.4 In BeX Mind (OpCode tool step)

Register an L1 MCP connection (config flows down to Redis; the key rides in Vault):

```jsonc
{
  "connection_name": "Bitrix24 Disk",
  "server_url": "https://btrxmcp001.besca.app/mcp",
  "transport":  "streamable_http",
  "timeout_ms": 30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" }
}
```

Then a tool step:

```json
{
  "id": "upload_contract", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "bitrix24-disk", "tool_name": "bitrix_file_upload" },
  "inputs": { "folder_id": "@input.folder_id", "name": "@input.filename", "content_base64": "@input.b64" }
}
```

Read outputs via OEL: `@upload_contract.output.file.ID`, `@upload_contract.output.file.DOWNLOAD_URL`.

### 4.5 In BeX Ops (source connector)

```
POST /api/v1/bexo/config/source/connect { "source_type": "mcp", "url": "https://btrxmcp001.besca.app/mcp" }
```

BeX runs `tools/list` and drafts one Capability per tool. Set the Bearer key on the
connection's auth.

### 4.6 Verify setup

```bash
curl -s https://btrxmcp001.besca.app/health
# {"status":"ok","server":"bitrix24-mcp","version":"1.0.0",...,"auth":"bearer","webhook":"env",...}

curl -s -X POST https://btrxmcp001.besca.app/mcp \
  -H "Authorization: Bearer <YOUR_BITRIX_API_KEY>" -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"bitrix_storage_list","arguments":{"entity_type":"common"}}}'
```

## 5. The agent workflow — how to drive it

```
                 ┌─ bitrix_storage_list {entity_type:"common"} → company drive storage ID
 find where ─────┤
                 └─ bitrix_storage_children {id} ─┐
                                                  ├─ bitrix_folder_children {id} → the folder ID + file IDs
 (optional) bitrix_folder_create {parent_id,name}┘
        │
        ├─ UPLOAD:   bitrix_file_upload {folder_id, name, content_base64}
        ├─ DOWNLOAD: bitrix_file_download {id} → {name, content_base64}
        └─ MANAGE:   rename / move / copy / delete(trash) / upload_version
```

**Golden rules**

1. **Find IDs first** — `bitrix_storage_list` → `..._children`. Never guess a numeric ID.
2. The **company drive** is the storage with `ENTITY_TYPE == "common"`.
3. Upload/download carry bytes as **base64** (`content_base64`).
4. `generate_unique_name` defaults to true on upload — collisions auto-rename, not error.
5. **Rename keeps the extension**, or the file corrupts.
6. `move` can't cross storages; `copy` can.
7. Delete is **trash by default** (recoverable via `disk.file.restore`); `permanent:true` is irreversible.
8. Don't cache `DOWNLOAD_URL` — it's short-lived; re-fetch metadata.

## 6. Reading tool results

Object-returning tools put the payload in **`structuredContent`** (and a `text` copy):

- `bitrix_file_upload` → `structuredContent.file` = the created object → address
  `…output.file.ID`, `…output.file.DOWNLOAD_URL`, `…output.file.SIZE`.
- `bitrix_*_children` → `{ count, total, truncated, items }` → iterate `…output.items[]`
  (each has `ID`, `NAME`, `TYPE`).
- `bitrix_file_download` → `{ name, size, content_base64 }`.
- `bitrix_rest_call` → the raw Bitrix envelope `{ result, total?, next?, time }`.

## 7. Error handling

| Situation | What you get | Agent should |
|---|---|---|
| Insufficient Bitrix permission | `isError:true`, `… ACCESS_DENIED` | grant the webhook user access / the `disk` scope |
| Bad file/folder/target id | `isError:true`, `ERROR_NOT_FOUND` | re-list to get a valid ID |
| Duplicate name | `isError:true`, `DISK_OBJ_22000` | set `generate_unique_name:true` |
| Rate/burst limit | `isError:true`, `QUERY_LIMIT_EXCEEDED` (503) | back off; ~2 req/sec on standard plans |
| Missing required arg | JSON-RPC `-32602` | supply the argument |
| Unknown tool | JSON-RPC `-32601` | fix the tool name |
| Bad inbound key | HTTP `401` | fix `BITRIX_API_KEY` header |
| No webhook configured | `isError:true`, "No Bitrix24 webhook configured" | set `BITRIX_WEBHOOK_URL` or send `X-Bitrix-Webhook` |

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `/health` shows `webhook:"header-only"` | No `BITRIX_WEBHOOK_URL` secret set — either set it, or always send `X-Bitrix-Webhook`. |
| Every call → "No Bitrix24 webhook configured" | Neither the secret nor the header is present. |
| All calls → `ACCESS_DENIED` | The webhook lacks the `disk` scope, or its user can't see that drive/folder. Recreate the webhook with Drive scope. |
| Upload rejected "over the N MB cap" | File exceeds `BITRIX_MAX_UPLOAD_MB`. Raise the var, or use the two-step `uploadUrl` flow via `bitrix_rest_call`. |
| `401` on every `/mcp` call | Missing/incorrect `Authorization: Bearer` vs `BITRIX_API_KEY`. |
| Downloaded `DOWNLOAD_URL` 404s later | It expired — re-fetch with `bitrix_file_get` / `bitrix_file_download`. |

## Appendix — Tool quick reference

**Storage**

| Tool | Method | Purpose |
|---|---|---|
| `bitrix_storage_list` | `disk.storage.getlist` | List drives; company = `ENTITY_TYPE=="common"` |
| `bitrix_storage_get` | `disk.storage.get` | One storage's metadata |
| `bitrix_storage_children` | `disk.storage.getchildren` | Root files/folders of a storage |

**Folder**

| Tool | Method | Purpose |
|---|---|---|
| `bitrix_folder_children` | `disk.folder.getchildren` | List a folder's contents |
| `bitrix_folder_get` | `disk.folder.get` | Folder metadata |
| `bitrix_folder_create` | `disk.folder.addsubfolder` | Create a subfolder |
| `bitrix_folder_delete` | `disk.folder.markdeleted` / `deletetree` | Trash (or permanently delete) a folder |
| `bitrix_folder_public_link` | `disk.folder.getExternalLink` | Public no-login shareable link for a folder |

**File**

| Tool | Method | Purpose |
|---|---|---|
| `bitrix_file_get` | `disk.file.get` | File metadata + fresh `DOWNLOAD_URL` |
| `bitrix_file_upload` | `disk.folder.uploadfile` | Upload a new file (base64) |
| `bitrix_file_download` | `disk.file.get` + GET | Download bytes (base64) or just the URL |
| `bitrix_file_public_link` | `disk.file.getExternalLink` | Public no-login shareable link for a file |
| `bitrix_file_upload_version` | `disk.file.uploadversion` | New version of an existing file |
| `bitrix_file_rename` | `disk.file.rename` | Rename (keep extension) |
| `bitrix_file_move` | `disk.file.moveto` | Move (same storage) |
| `bitrix_file_copy` | `disk.file.copyto` | Copy (any storage) |
| `bitrix_file_delete` | `disk.file.markdeleted` / `delete` | Trash (or permanently delete) a file |

**Generic**

| Tool | Method | Purpose |
|---|---|---|
| `bitrix_rest_call` | *any* | Call any scoped Bitrix24 REST method |
