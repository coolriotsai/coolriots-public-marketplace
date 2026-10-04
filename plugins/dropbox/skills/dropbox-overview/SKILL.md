---
name: dropbox-overview
description: How to use the Dropbox MCP tools — list/search files & folders, upload & download (base64), move/copy/delete, revisions & restore, shared links, account/space info, plus AI transcription (audio/video → text) and document→Markdown/OCR over the Dropbox API v2. Use when the user asks about Dropbox files, folders, uploads/downloads, shared links, storage, transcribing media, or converting documents.
---

# Dropbox — tool guide

This server wraps the **Dropbox API v2** and exposes 23 `dropbox_*` tools. The connection is
**persistent**: the server holds a non-expiring refresh token and mints access tokens itself, so you
never handle Dropbox credentials.

## The auth model (read this first)

- **Inbound:** calling this server needs a Bearer key (the MCP client / BeX supplies it). You never
  pass Dropbox credentials as tool arguments.
- **Upstream:** the Dropbox app key/secret + refresh token live in Worker secrets (single-account) or
  ride on `X-Dropbox-*` headers (multi-tenant). Every call runs as the authorized Dropbox account.

## Paths (important)

- The account **root is `""`** (an empty string) — NOT `"/"`. A subfolder is `"/Reports/2026"`; a
  file is `"/Reports/2026/q3.pdf"`.
- A stable **`"id:..."`** (from any tool's `id` field) can be used anywhere a path is accepted, and
  survives moves/renames.

## Common workflows

**Browse** → `dropbox_list_folder` with `path:""` for the root; pass `recursive:true` to walk the
tree, or page with the returned `cursor` (call again with just `cursor`).

**Browse a shared FOLDER link** (someone else's, or public — without adding it to the account) →
`dropbox_list_folder` with `shared_link_url:"<folder link>"`; then `path` is relative to the link
root (`""` = top level, `/Sub` traverses deeper), and `cursor` pages within the link. Download a file
you find inside with `dropbox_get_shared_link_file` (`url` + that file's `path`).

**Find a file** → `dropbox_search` with a `query` (optionally scoped by `path`). Returns metadata
entries; take `path_lower` or `id` from a match to act on it.

**Read a file** → `dropbox_download` returns `content_base64` for small files. For large files or to
hand a link to another system, call it with `url_only:true` (or use `dropbox_get_temporary_link`) to
get a ~4h direct-download URL.

**Write a file** → `dropbox_upload` with the full destination `path` and `content_base64`. Use
`mode:"overwrite"` to replace, or the default `mode:"add"` (with `autorename` on) to avoid clobbering.

**Organize** → `dropbox_create_folder`, `dropbox_move` (also renames), `dropbox_copy`,
`dropbox_delete` (soft-delete; recoverable).

**Versioning** → `dropbox_list_revisions` then `dropbox_restore` with a `rev` to roll back.

**Import a URL / grab a shared-link file into the account** → `dropbox_save_url` with a `path` and a
public `url` fetches it **server-side** (no size limit, nothing streams through the client). This is
how to transcribe a video that lives in a shared folder link: `dropbox_save_url` the file (append
`?dl=1` to the link) into the account, then `dropbox_get_transcript` on the saved path (get_transcript
can't read a shared-link file directly). Delete the temp copy afterward with `dropbox_delete`.

**Share** → `dropbox_create_shared_link` returns a public URL (append `?dl=1` for a forced download).

**Pull data from a shared link (incl. links others sent you)** → `dropbox_get_shared_link_metadata` reads a link's name/type/size; `dropbox_get_shared_link_file` downloads its bytes (base64). For a link to a folder, pass `path` to pick one file inside it; use `link_password` for protected links.
It returns the existing link if one already exists. `dropbox_list_shared_links` /
`dropbox_revoke_shared_link` manage them.

**Transcribe / convert (AI)** → `dropbox_get_transcript` turns an audio/video file into timestamped
text; `dropbox_get_markdown` turns a PDF/Word doc into Markdown (set `enable_ocr:true` for scanned
PDFs). Both take a `path` (or `id:`). They run asynchronously — if the result comes back with
`status:"in_progress"` and an `async_job_id`, call the same tool again with just that `async_job_id`
to get the finished output. (These are Dropbox's own AI features, bridged through this server so they
work unattended.)

**Check the connection** → `dropbox_whoami` (account identity) is the cheapest health check;
`dropbox_space_usage` reports quota.

## Anything else

`dropbox_rpc_call` is an escape hatch for any Dropbox API v2 **RPC** endpoint not wrapped above (e.g.
`sharing/add_folder_member`, `file_requests/list_v2`): pass `endpoint` (the path after `/2/`) and a
`params` object. Byte (content) endpoints are not reachable here — use `dropbox_upload` /
`dropbox_download`.

## Notes

- Deletes are recoverable (soft delete); don't assume permanent removal.
- Single-request uploads cap at ~150 MB; larger files need the upload-session flow via
  `dropbox_rpc_call`.
- Some sharing settings (password, expiry, team-only) require a paid Dropbox plan.
