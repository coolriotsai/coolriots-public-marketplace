---
name: bitrix24-oauth-overview
description: How to use the multi-user (per-user OAuth) Bitrix24 Disk MCP server — each user logs in once and sees their OWN drive. Covers the login flow, the login_required response, per-user API keys, the email identity, and the same disk tools. Load when a task involves per-user Bitrix24 file access.
---

# Bitrix24 (per-user OAuth) — overview & how to drive it

This is the **multi-user** Bitrix24 Disk server: each end user authenticates to their
**own** Bitrix24 account (like Google Drive / OneDrive / Dropbox). Same 18 `bitrix_*` Disk
tools as the webhook server — the difference is purely identity.

## Identity model

- Every tool takes an **`email`** identifying the connected user.
- With a **per-user API key** (minted at login), `email` is injected from the key — you
  don't pass it, and the key can only ever reach that user's drive.
- With a **master key** (`BITRIX_API_KEY`), you pass `email` explicitly (back-office/BeX).
- The server holds each user's Bitrix OAuth tokens server-side (encrypted, per-email
  Durable Object) and refreshes them automatically. Tool calls never carry Bitrix tokens.
- One deployment serves **one Bitrix24 portal** (a Bitrix local app is single-portal).

## First-run: the login flow

If a user hasn't connected, a tool call returns — not an error — a **`login_required`**:

```json
{ "status": "login_required", "login_url": "https://<host>/connect?email=you@company.com" }
```

Send the user to that `login_url`. They authorize on their Bitrix24 portal, and the page
shows a **per-user API key once**. From then on, calls with that key (as
`Authorization: Bearer <key>`) act as them — no `email` needed. Re-connecting rotates the key.

## Using the tools (identical to the webhook server)

Reaching the user's company drive:
```
bitrix_storage_list { }                        → pick the "common" storage (or the user's own)
bitrix_storage_children { "id": "<storageId>" }
bitrix_folder_children { "id": "<folderId>" }
```
Upload / download / share:
```
bitrix_file_upload   { "folder_id": "...", "name": "report.pdf", "content_base64": "<b64>" }
bitrix_file_download { "id": "<fileId>" }                → { name, size, content_base64 }
bitrix_file_public_link { "id": "<fileId>" }             → { public_url }   (no-login share link)
```
Everything runs **as the connected user**, with that user's own Disk permissions.

## Error meanings

| You get | Means | Do |
|---|---|---|
| `structuredContent.status == "login_required"` | that user has no valid token | send them to `login_url` |
| `isError:true`, `expired_token` | rare mid-call expiry | retry once (the server refreshes proactively) |
| `isError:true`, `ACCESS_DENIED` | the user lacks permission on that object | expected per-user behaviour |
| `-32602` | missing `email` (master-key caller) or a required arg | supply it |
| HTTP 401 | bad/missing inbound key | fix the Bearer key |

## Golden rules

1. A `login_required` result is normal for a new user — surface the `login_url`, don't treat it as failure.
2. With a per-user key, never send `email` (the key is bound to one user; a mismatched `email` is rejected).
3. Same Disk semantics as the webhook server: base64 bytes, rename keeps extension, delete = trash by default, `move` can't cross storages.
4. Public links (`bitrix_*_public_link`) need external links enabled on the portal.

See the sibling **[bitrix24](../../bitrix24/)** server for the single service-account
(company-drive) model; this one is per-user.
