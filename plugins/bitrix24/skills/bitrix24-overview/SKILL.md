---
name: bitrix24-overview
description: How to use the Bitrix24 Disk MCP server — auth model, how to reach the company drive, uploading and downloading files (base64), IDs, error meanings, and the generic REST escape hatch. Load when a task involves Bitrix24 files, the company/group drive, or any Bitrix24 REST call.
---

# Bitrix24 MCP — overview & how to drive it

This server wraps the **Bitrix24 Disk module** (the company drive, group drives, and
personal drives) plus a generic REST passthrough. 16 `bitrix_*` tools.

## Auth model (two separate credentials)

1. **Inbound (who may call the server):** `Authorization: Bearer <BITRIX_API_KEY>`.
   The Claude plugin / BeX connection supplies it. `/health` is open; `/mcp` is gated.
2. **Upstream (how the server calls Bitrix24):** a Bitrix24 **inbound webhook** URL —
   `https://YOURCO.bitrix24.com/rest/<user_id>/<code>/`. It is a **Worker secret**
   (`BITRIX_WEBHOOK_URL`), so it is **never a tool argument**. For multi-portal use,
   a caller may instead send an `X-Bitrix-Webhook` header. All Disk operations run as
   the webhook's owning user, with that user's permissions.

You never pass the webhook or a Bitrix token in tool arguments.

## Reaching the company drive (the usual first step)

Bitrix has several storages. The **company/common drive** is the one whose
`ENTITY_TYPE` is `"common"`.

```
bitrix_storage_list { "entity_type": "common" }   → pick the storage ID
bitrix_storage_children { "id": "<storageId>" }    → list root files/folders
bitrix_folder_children { "id": "<folderId>" }      → descend into a folder
```

Every Disk object has `ID`, `NAME`, and `TYPE` (`"file"` or `"folder"`). Files also
carry `SIZE`, `FILE_ID`, and a short-lived `DOWNLOAD_URL`. IDs come back as strings.

## Uploading a file

Provide the bytes as **base64** in `content_base64`:

```
bitrix_file_upload {
  "folder_id": "<targetFolderId>",
  "name": "report.pdf",
  "content_base64": "<base64>",
  "generate_unique_name": true      // auto-rename on collision instead of erroring
}
```

Returns the created file object (incl. a fresh `DOWNLOAD_URL`). The base64 body is
capped by `BITRIX_MAX_UPLOAD_MB` (default 24 MB); for larger files use the two-step
`uploadUrl` flow via `bitrix_rest_call` (`disk.folder.uploadfile` with no
`fileContent`, then a multipart POST to the returned `uploadUrl`).

## Downloading a file

```
bitrix_file_download { "id": "<fileId>" }               → { name, size, content_base64 }
bitrix_file_download { "id": "<fileId>", "url_only": true }  → just the DOWNLOAD_URL
```

`DOWNLOAD_URL` is pre-authenticated but **short-lived and regenerated on each metadata
fetch** — don't cache it; call `bitrix_file_get` / `bitrix_file_download` again.

## Deleting is reversible by default

`bitrix_file_delete` / `bitrix_folder_delete` move to **trash** (recoverable via
`bitrix_rest_call` → `disk.file.restore`). Pass `"permanent": true` only to delete
irreversibly.

## The generic escape hatch

For anything without a dedicated tool — other Disk methods, CRM, tasks, users:

```
bitrix_rest_call { "method": "crm.deal.list", "params": { "filter": { ">OPPORTUNITY": 1000 } } }
bitrix_rest_call { "method": "disk.file.getVersions", "params": { "id": "123" } }
```

The method must be within the webhook's granted scopes.

## Error meanings

| You get | Means | Do |
|---|---|---|
| `isError: true`, text `Bitrix24 … error: ACCESS_DENIED` | webhook user lacks permission | grant the webhook's user access, or the `disk` scope |
| `isError: true`, `ERROR_NOT_FOUND` | bad id (file/folder/target) | re-list to get a valid ID |
| `isError: true`, `DISK_OBJ_22000` | duplicate name | set `generate_unique_name: true` |
| `isError: true`, `QUERY_LIMIT_EXCEEDED` (503) | rate/burst limit | back off; standard plans allow ~2 req/sec |
| `-32602` | missing required argument | supply it |
| `-32601` | unknown tool name | check the tool name |
| HTTP 401 | bad/missing inbound Bearer | fix `BITRIX_API_KEY` |

## Golden rules

1. Find the storage/folder ID first (`bitrix_storage_list` → `..._children`); don't guess IDs.
2. Uploads and downloads carry bytes as **base64**.
3. Renames must keep the file's extension or the file corrupts.
4. `moveto` cannot cross storages; `copyto` can.
5. Prefer trash (default) over `permanent: true`.
