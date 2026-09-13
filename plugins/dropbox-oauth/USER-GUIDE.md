# Dropbox OAuth (per-user) MCP Server — User & Integration Guide

Multi-user Dropbox where **each person connects their own account**. Sibling of the single-account
[`servers/dropbox`](../dropbox); same 20 tools, different identity model. Per-tool I/O:
[`../dropbox/DOCUMENTATION.md`](../dropbox/DOCUMENTATION.md).

---

## 1. When to use this vs. the single-account server

- **`servers/dropbox`** (single account): one shared/service Dropbox for unattended BeX automation.
- **This server** (`dropbox-oauth`): many distinct users, each acting on **their own** Dropbox,
  connected once via a browser. This is the "log into my own Dropbox" model (like Dropbox's own beta
  MCP), but hosted by you with tokens kept server-side.

---

## 2. One-time server setup

1. **Dropbox app** — reuse your existing app or create one (<https://www.dropbox.com/developers/apps>,
   Scoped access). On the app:
   - **Permissions:** enable `account_info.read`, `files.metadata.read`, `files.content.read`,
     `files.content.write`, `sharing.read`, `sharing.write` (must match `DROPBOX_SCOPES`).
   - **OAuth 2 → Redirect URIs:** add `https://dropbox-oauth.besca.app/redirect` (and
     `http://localhost:8787/redirect` for local dev). *This is what the "Redirect URIs" field is for.*
2. **Development vs Production:** a Dropbox app in **Development** status can be linked by only a limited
   number of accounts. To onboard many users, submit the app for **Production** approval in the App
   Console. (Reusing the single-account service app is fine for a pilot; consider a dedicated app for
   production multi-user.)

## 3. Deploy

```bash
cd servers/dropbox-oauth
npm install && npm run build
npx wrangler deploy --env staging
npx wrangler secret put DROPBOX_CLIENT_ID     --env production   # App key
npx wrangler secret put DROPBOX_CLIENT_SECRET --env production   # App secret
npx wrangler secret put TOKEN_ENC_KEY         --env production   # openssl rand -base64 32  (encrypts stored refresh tokens)
npx wrangler secret put DROPBOX_API_KEY       --env production   # optional inbound master bearer (for BeX/back-office)
npx wrangler deploy --env production
curl -s https://dropbox-oauth.besca.app/health                  # expect "configured":true
```

## 4. How each user connects

1. Open `https://dropbox-oauth.besca.app/connect?email=<their email>` in a browser.
2. Sign into **their own** Dropbox → **Allow**.
3. Copy the **per-user API key** shown once. Use it as `Authorization: Bearer <key>` on `/mcp`.

Until connected, any tool call returns `{ "status":"login_required", "login_url":"…" }`.

## 5. Register with BeX

- **Per-user connections:** each user's BeX MCP connection uses `server_url`
  `https://dropbox-oauth.besca.app/mcp`, `transport streamable_http`, `auth bearer` with **that user's
  per-user API key**. No `email` argument needed — the key identifies them.
- **Master/back-office:** one connection with the `DROPBOX_API_KEY` master bearer; pass an `email`
  argument on tool steps to select the account. Handy for automations that act across users.
- Tools that return `login_required` should be handled by surfacing the `login_url` to the user.

## 6. Operations

- **Persistent:** Dropbox refresh tokens don't expire or rotate; the server mints access tokens on
  demand — no per-user re-login unless they revoke access (then they get `login_required` and reconnect).
- **Security:** refresh tokens are AES-GCM encrypted at rest with `TOKEN_ENC_KEY`, inside a per-user
  Durable Object. Rotating `TOKEN_ENC_KEY` invalidates stored tokens (users reconnect).
- **AI tools:** `dropbox_get_transcript` / `dropbox_get_markdown` work per-user too — each user's token
  drives Dropbox's official MCP. Same async `async_job_id` polling as the single-account server.

Maintained by **Cool Riots Pte. Ltd.** — proprietary.
