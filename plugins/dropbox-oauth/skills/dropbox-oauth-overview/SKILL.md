---
name: dropbox-oauth-overview
description: How to use the multi-user Dropbox MCP tools, where each user connects their OWN Dropbox via a browser login. Covers the connect flow, the login_required response, per-user vs master keys, and the 23 dropbox_* file/sharing/AI tools. Use when the user asks about connecting their Dropbox account, per-user Dropbox access, or gets a login_required response.
---

# Dropbox (multi-user, per-user login) — tool guide

This server gives **each user access to their own Dropbox**. The 23 `dropbox_*` tools are the same as
the single-account server (list/search/upload/download/move/copy/delete, revisions, shared links, and
the AI `dropbox_get_transcript` / `dropbox_get_markdown` tools) — see the `dropbox-overview` skill for
how each works. What's different here is **logging in**.

## Connecting an account (do this first)

- A user connects by opening **`https://dropbox-oauth.besca.app/connect?email=<their email>`** in a
  browser, signing into their own Dropbox, and clicking **Allow**.
- They get a **per-user API key** shown once. It's used as `Authorization: Bearer <key>` and already
  identifies them — you don't pass an `email` argument.

## The `login_required` response

If you call any tool for a user who hasn't connected (or whose access was revoked), the tool returns a
**closed result** (not an error):

```json
{ "status": "login_required", "login_url": "https://dropbox-oauth.besca.app/connect?email=..." }
```

When you see this, send the `login_url` to the user to complete the browser login, then retry.

## Two ways to call

- **Per-user key** (normal): the key encodes the identity — just call the tool. No `email` needed.
- **Master key** (BeX / back-office): pass an **`email`** argument on each call to pick whose Dropbox
  to act on.

## Notes

- Login is once per user; the server keeps their tokens and refreshes access automatically.
- Re-connecting issues a new key and invalidates the previous one.
- Everything else (paths are `""` for root, soft deletes, async AI tools polling by `async_job_id`)
  behaves exactly as in the `dropbox-overview` skill.
