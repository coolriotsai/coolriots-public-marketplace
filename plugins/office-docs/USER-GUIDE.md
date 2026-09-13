# office-docs — User & Integration Guide

How to set up the Office-Docs MCP server and drive it from an agent workflow (a
document-generating Digital Employee, a Claude session, or a BeX OpCode). It turns
structured JSON into **Microsoft Word (.docx), PowerPoint (.pptx), Excel (.xlsx)**
and **PDF**, fills stored Office templates, and hands back a temporary **download
link**. For the tool-by-tool reference — payloads, block/slide/sheet shapes, and
template models — see [README.md](./README.md) and [DOCUMENTATION.md](./DOCUMENTATION.md);
for architecture and maintenance notes see [CLAUDE.md](./CLAUDE.md); for a BeX-only
walkthrough see [BEX-CONNECT-GUIDE.md](./BEX-CONNECT-GUIDE.md).

> **This server is a stateful document factory.** Unlike the thin API wrappers in
> this repo, it *does* keep state: it stores the generated file and template bytes
> in Cloudflare R2 and an ownership registry (users, files, templates,
> email-verifications) in D1. The caller's **Bearer token is its identity** — a
> per-user API key (or an OAuth email login) that owns everything it creates. The
> agent supplies the content and reads back a download link; the server does the
> rendering, storage, expiry, and access control.

---

## 1. What this server is (and is not)

| It **does** | It **does not** do |
|---|---|
| Generate Word / PowerPoint / Excel from structured `blocks[]` / `slides[]` / `sheets[]` | Convert an uploaded Office file to PDF with full fidelity (PDF is a content re-render, not a pixel copy) |
| Optionally emit a PDF re-render alongside the native file | Offer PDF output for **template render** (Model A) results — native format only |
| Store designer-authored templates and fill their `{placeholders}` (Model A) | Author or design the content — the agent decides what goes in each block/slide/cell |
| Build branded decks by choosing a layout per slide from a `.pptx` master (Model B) | Keep files forever — generated files expire (default 24h) and are purged hourly |
| Store files/templates in R2, own them per user in D1, and return a temporary download link | Store any secret in clear — API keys and download codes are kept only as SHA-256 hashes |
| Mint per-user API keys (self-service signup, OAuth login, or admin provisioning) | Decide *who* may sign up or *what* to generate — that's the operator / agent |

The division is deliberate: **agent judgement in (what content, which template,
which layout), deterministic rendering + storage + access control out.** The server
retains file/template state; the agent carries the ids and the download link.

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://docsmcp001.besca.app/mcp` (POST, JSON-RPC). URL-key variant for header-less clients: `GET/POST https://docsmcp001.besca.app/mcp/k/<key>` |
| **Download endpoint** | `GET https://docsmcp001.besca.app/download/<file_id>?code=<code>` (open route; the `?code` is the credential; authenticated mode only) |
| **Signup / OAuth routes** | `/signup` (magic-link → key), `/connect` + `/verify` (OAuth login), `/.well-known/oauth-protected-resource` (RFC 9728 discovery) |
| **Service** | `office-docs-mcp-server` (Cloudflare Worker; staging `office-docs-mcp-server-staging`, prod `office-docs-mcp-server-prod`; `/health` server id `office-docs-mcp`) |
| **Transport** | MCP over Streamable HTTP (JSON-RPC 2.0) |
| **Inbound auth** | `Authorization: Bearer <token>` — the token **is** the identity. Resolves to the **admin key** (`DOCS_ADMIN_KEY`), a **per-user API key** (`docs_…`, hash in D1), or a **gateway OAuth JWT** (Claude connector). Missing/unknown → HTTP `401` |
| **Worker secrets** | `DOCS_ADMIN_KEY` (gates `docs_admin_user_create`) · `TOKEN_ENC_KEY` · `DELEGATION_SECRET` (shared OAuth-gateway secret) · `SENDGRID_API_KEY` (magic-link email) · optional `R2_ACCOUNT_ID` / `R2_ACCESS_KEY_ID` / `R2_SECRET_ACCESS_KEY` (presigned mode) |
| **Health** | `GET https://docsmcp001.besca.app/health` (open, no auth) — reports `env`, `auth`, `oauth`, `signup`, `presigned_mode`, `formats`, `tool_count`, `retention` |
| **Tools** | 11 (`docs_*`) — document creation, templates (Model A), decks (Model B), files, admin |
| **State** | **stateful** — R2 stores file/template bytes; D1 holds users / files / templates / email-verifications. Files expire (default 24h, ≤ 7d) and are purged by an hourly cron; templates persist until deleted |
| **Version** | `0.1.0` (from `package.json`; also the MCP `serverInfo.version`) — see [VERSIONING.md](../../docs/VERSIONING.md) |
| **Formats** | `docx`, `pptx`, `xlsx`, `pdf` |
| **Plugin** | `office-docs` (`.claude-plugin/plugin.json` present) — ships the hosted `/mcp` URL but **no** auth header; you supply the Bearer key |

> **Version note:** `package.json` is `0.1.0` and the MCP `initialize` handshake
> reports `serverInfo.version: "0.1.0"`. The current `/health` payload does **not**
> yet include the `version` / `protocolVersion` fields that [VERSIONING.md](../../docs/VERSIONING.md)
> prescribes — it reports `tool_count`, `auth`, `oauth`, `signup`, `presigned_mode`,
> `formats`, and `retention` instead. `<confirm: add version/protocolVersion/commit/builtAt
> to /health per VERSIONING.md>`.

---

## 3. Access & identity — the Bearer token *is* the caller

This is the single most important thing to get right. There is no separate "who may
call" vs "which account" split here: **the Bearer token you present identifies you,
and it comes in one of two grades.**

| Token | Answers | Where it comes from | What it can do |
|---|---|---|---|
| **Per-user API key** (`docs_…`) | *Which user owns the files/templates?* | Self-service `/signup`, OAuth email login, or minted by an admin | Call every document/template tool; owns everything it creates. This is the normal token |
| **Admin key** (`DOCS_ADMIN_KEY`) | *Who may provision new users?* | Worker secret, set by the operator | **Only** `docs_admin_user_create` (mint per-user keys). It is **rejected** on file/template tools with `This tool requires a per-user API key` |

An **OAuth connector** (Claude) is a third way to *become* a per-user identity: Claude
runs an email magic-link sign-in against the shared gateway (`auth.besca.app`), and
the verified email is mapped to a D1 user — no key to copy or paste.

**Three ways a user gets a per-user key** (all key on **email** as the identity):

- **Self-service signup:** open `https://docsmcp001.besca.app/signup`, enter your
  email, click the magic link (valid ~30 min, one use). The page shows your `docs_…`
  key **once** — copy it.
- **OAuth (Claude):** add the `/mcp` URL as a custom connector; Claude runs the
  email login — no key to paste.
- **Admin provisioning:** an operator with the admin key mints a key for you (see §4.1).

> **Do not confuse the two grades.** A `401` means the Bearer token is not a known
> key at all. `This tool requires a per-user API key` means you used the **admin**
> key on a document tool — switch to a `docs_…` key. `docs_admin_user_create
> requires the admin key` is the reverse.

---

## 4. Setup — pick your integration path

### 4.1 Set / rotate keys

The **admin key** is a Worker secret; per-user keys are minted (never hand-set) and
stored only as hashes.

```bash
cd servers/office-docs

# Admin key — gates docs_admin_user_create (comma-separate multiple for rotation)
npx wrangler secret put DOCS_ADMIN_KEY --env production
# paste: key1,key2   (any listed key is accepted; remove one to revoke it)

# Mint a per-user key for someone (returns a docs_… key, shown once):
curl -s https://docsmcp001.besca.app/mcp \
  -H "Authorization: Bearer $DOCS_ADMIN_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"docs_admin_user_create","arguments":{"email":"alice@example.com"}}}'
# → structuredContent.api_key = "docs_…"  (store it; it is not recoverable)
```

Other secrets the operator sets once per environment: `TOKEN_ENC_KEY`
(`openssl rand -base64 32`), `DELEGATION_SECRET` (**must equal** the shared value on
the `auth.besca.app` gateway — never generate a fresh one), `SENDGRID_API_KEY` (plus
a SendGrid-verified `MAIL_FROM`) for magic-link email, and the `R2_*` trio only if you
use presigned download links. See [README.md](./README.md) for full provisioning.

### 4.2 As a Claude plugin

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install office-docs
```

The plugin (`.claude-plugin/plugin.json`) registers the hosted server
`https://docsmcp001.besca.app/mcp` but ships **no** auth header — supply your per-user
key in the MCP `headers` config as `Authorization: Bearer docs_…`. For connector
dialogs that can't send a header (some Claude.ai / Cowork paths), use the URL-key
route with a dedicated, independently-revocable key:

```
https://docsmcp001.besca.app/mcp/k/docs_YOUR_KEY
```

A key in a URL is weaker than a header (it can surface in logs) — prefer the header
form where supported. Or skip keys entirely with the **OAuth connector** below.

### 4.3 As a raw MCP endpoint (any MCP client)

```json
{
  "mcpServers": {
    "office-docs": {
      "type": "http",
      "url": "https://docsmcp001.besca.app/mcp",
      "headers": { "Authorization": "Bearer docs_YOUR_KEY" }
    }
  }
}
```

The `Authorization` header carries your per-user `docs_…` key. There is no separate
upstream credential — this token is both "who may call" and "whose files these are".

### 4.4 As an OAuth connector (Claude, no key)

In Claude, add `https://docsmcp001.besca.app/mcp` as a **custom connector** by URL.
The unauthenticated `/mcp` answers `401` with a `WWW-Authenticate: Bearer
resource_metadata="…"` header, so Claude auto-discovers the gateway
(`auth.besca.app`), registers, and runs the email magic-link login. Access is bound
to your verified email — no key to copy. (Open the emailed link on the same device
you started from.)

### 4.5 In BeX Mind (OpCode tool step)

Register an L1 MCP connection (bex-server CRUD or the AI-Lab "MCP Builder" tab):

```jsonc
{
  "connection_name": "Office-Docs",
  "server_url": "https://docsmcp001.besca.app/mcp",
  "transport":  "streamable_http",
  "timeout_ms": 30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" }
}
```

Put the per-user `docs_…` key in **BeX Vault** under
`mcp.<connection_id>.bearer_token` (not in plaintext L1 config). Reference a tool in
an OpCode step:

```jsonc
{
  "id": "make_report", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "office-docs", "tool_name": "docs_word_create" },
  "inputs": {
    "filename": "@input.name",
    "blocks":   "@input.blocks",
    "output_formats": ["docx", "pdf"]
  }
}
```

Read outputs downstream via OEL: `@make_report.output.files` is an array of
`{ download_url, download_code, format, expires_at, … }`.

### 4.6 In BeX Ops (source connector)

```
POST /api/v1/bexo/config/source/connect  { "source_type": "mcp", "url": "https://docsmcp001.besca.app/mcp" }
```

BeX runs `tools/list` and auto-drafts one Capability per tool (each stamped
`operation_type: "action"`). Supply the per-user `docs_…` key in the connection's
bearer auth config so drafted Capabilities can call the server.

### 4.7 Verify setup

```bash
# 1. Health (open, no auth) — confirms the server is up and its auth/oauth/signup state
curl -s https://docsmcp001.besca.app/health
# → {"status":"ok","server":"office-docs-mcp","env":"production",
#    "auth":"per-user-key (+admin)","oauth":"gateway","signup":"open",
#    "presigned_mode":"unconfigured","formats":["docx","pptx","xlsx","pdf"],
#    "tool_count":11,"retention":"expiring (default 86400s)","time":"..."}

# 2. A real tool call — generate a one-block Word doc and get a download link
curl -s -X POST https://docsmcp001.besca.app/mcp \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer docs_YOUR_KEY' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"docs_word_create",
                 "arguments":{"filename":"hello",
                   "blocks":[{"type":"paragraph","text":"Hello from office-docs."}],
                   "output_formats":["docx"]}}}'
# → structuredContent.files[0].download_url  (hand this to the user)
```

If the Bearer key is wrong or missing you get HTTP `401` before any rendering. If you
present the **admin** key here you get `This tool requires a per-user API key`.

---

## 5. The agent workflow — how to drive it

The tools are atomic building blocks; the agent sequences them. The canonical flow is
**generate a document from content and hand back a link**, with two template variants.

```
 Trigger (report due, form to fill, deck to build) ───────────────────────────┐
                    │  AGENT (judgement): what content, which template/layout   │
                    └───────────────────────────────────────────────────────────┘
                                     │
  ── Path A: create from scratch ───────────────────────────────────────────────
   1. Create   docs_word_create / docs_powerpoint_create / docs_excel_create
               (blocks[] / slides[] / sheets[]; output_formats ["docx"|"pptx"|"xlsx", "pdf"?])
   2. Return   read files[] → give the user download_url (+ download_code)

  ── Path B: fill a template (Model A — fixed {tags}) ──────────────────────────
   1. Store    docs_template_create  (name, format, content_base64)  → template_id + placeholders
   2. Discover docs_template_get / docs_template_list  (see exact placeholder names)
   3. Render   docs_template_render  (template_id + data → native file, no PDF)
   4. Return   files[] → download_url

  ── Path C: build a deck from a master (Model B — pick layouts) ───────────────
   1. Store    docs_template_create  (format "pptx" — a branded master)
   2. Inspect  docs_deck_inspect   → layouts[] (names + fields + what each is for)
   3. Compose  docs_deck_create    (one layout per slide; branding inherited)
   4. Return   files[] → download_url

   (any time) docs_file_get  → re-look-up a file you created + a fresh link
```

**Golden rules for the agent:**
1. **Surface the `download_code` immediately.** In `authenticated` mode the code is
   shown **once**, stored only as a hash, and is **not recoverable** — pass it to the
   user with the link. Losing it means regenerating the file.
2. **Files expire; templates persist.** Generated files carry `expires_at` (default
   24h, max 7d) and are purged hourly. Don't treat a link as permanent — regenerate,
   or raise `expires_in_seconds` / `max_downloads` at create time. Templates stay
   until deleted.
3. **Learn placeholders/layouts before you fill.** Call `docs_template_get` (Model A)
   or `docs_deck_inspect` (Model B) first; passing every discovered placeholder avoids
   the `Missing values for template placeholder(s)` error.
4. **Model A vs Model B.** `docs_template_render` fills fixed `{tags}` in a template
   (forms, fixed placement) and returns the **native format only**. `docs_deck_create`
   picks a layout per slide from a `.pptx` master (AI-composed branded decks, unlimited
   slides).
5. **PDF is a content re-render, not a conversion.** Add `"pdf"` to `output_formats`
   on the create tools for a clean pdf-lib re-render of the same content — it is **not**
   a fidelity copy of the Office file and is **not** offered for template render output.
6. **Filenames are base names only.** No extension — the server adds one per format.
7. **Use the right key.** Document/template tools need a per-user `docs_…` key; the
   admin key is only for `docs_admin_user_create`.

---

## 6. Reading tool results — files and the download link

Every result is a JSON object in **`structuredContent`** (with a `text` copy of the
same JSON). Shapes to expect:

- **Create / render** (`docs_word_create`, `docs_powerpoint_create`,
  `docs_excel_create`, `docs_template_render`, `docs_deck_create`) → `{ files: [...] }`,
  one entry per requested format:

  ```json
  { "files": [
    { "format": "docx", "file_id": "file_…", "filename": "Q3-Board-Report.docx",
      "content_type": "application/vnd.openxmlformats-officedocument.wordprocessingml.document",
      "size": 18213, "download_mode": "authenticated",
      "download_url": "https://docsmcp001.besca.app/download/file_…?code=K7M9PQ2R",
      "download_code": "K7M9PQ2R", "expires_at": "2026-08-19T09:00:00Z" }
  ]}
  ```

  Give the user the `download_url`. In `authenticated` mode the `download_code` is
  embedded in the URL **and** returned separately — surface it now; it is not
  recoverable later.
- **Template metadata** (`docs_template_create`, `docs_template_get`,
  `docs_template_list`) → `{ template_id, name, format, placeholders: [...] }` (a list
  wraps them in `templates: [...]`).
- **Layout catalog** (`docs_deck_inspect`) → `{ template_id, layouts: [ { layout,
  type, placeholders: ["title","subtitle","body","body2"], use_for, description } ] }`.
  Pass a `layout` name back as `slides[].layout` in `docs_deck_create`.
- **File lookup** (`docs_file_get`) → the file metadata plus `expired`,
  `download_count`, `max_downloads`, and a fresh `download_url` where possible
  (authenticated links still need the original `download_code`).
- **Admin provisioning** (`docs_admin_user_create`) → `{ user_id, email, api_key,
  note }` — `api_key` (`docs_…`) is shown **once**.

**Two download modes** (chosen with `download_mode`):

| Mode | Link | Needs | Controls |
|---|---|---|---|
| `authenticated` (default) | `/download/<file_id>?code=<code>` | the one-time `download_code` (stored only as a hash) | `max_downloads` (default 1; `0` = unlimited within TTL) · `expires_in_seconds` (default 24h, ≤ 7d) |
| `presigned` | a direct, time-limited R2 S3 URL | nothing (the URL is the credential) | requires the `R2_*` secrets to be configured |

In BeX/OEL, address fields directly, e.g. `@make_report.output.files` (the array) or
`@make_report.output.files[0].download_url`. If your client shows `structuredContent`
empty, read the `text` content — it is the same JSON.

## 7. Error handling for the agent

| Situation | What you get | Agent should |
|---|---|---|
| Missing / unknown Bearer token | HTTP `401`, JSON-RPC error `-32001` "Unauthorized" | fix the `Authorization: Bearer` header — it must be a `docs_…` key, the admin key, or a valid OAuth token |
| Admin key used on a document/template tool | Tool result `This tool requires a per-user API key` (`isError`) | switch to a per-user `docs_…` key; admin is only for provisioning |
| Per-user key used on `docs_admin_user_create` | `docs_admin_user_create requires the admin key` | use `DOCS_ADMIN_KEY` |
| Template render missing values | `Missing values for template placeholder(s): …` (`isError`) | supply every placeholder in `data`; call `docs_template_get` to list them |
| Unknown tool name | `Unknown tool: <name>` / JSON-RPC `-32601` | correct the tool name |
| Missing required argument | JSON-RPC `-32602` "Missing required parameter(s): …" | supply the argument (e.g. `blocks`, `slides`, `template_id`) and retry |
| Presigned mode requested but unconfigured | `Presigned URL mode is not configured` (`isError`) | set the `R2_*` secrets, or use `download_mode: "authenticated"` |
| Download link returns `410` | link expired or hit `max_downloads` | regenerate the file (raise `expires_in_seconds` / `max_downloads` if needed) |
| Download link returns `401` | missing/invalid `?code` on an authenticated link | use the original `download_code`; it is not recoverable if lost |

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `401 Unauthorized` on `/mcp` | The Bearer token isn't a known per-user key, the admin key, or a valid OAuth token. Re-provision with `docs_admin_user_create`, or re-run signup. |
| `This tool requires a per-user API key` | You called a file/template tool with the **admin** key. Use a `docs_…` key; admin is only for provisioning. |
| `docs_admin_user_create requires the admin key` | You called it with a per-user key. Use `DOCS_ADMIN_KEY`. |
| `Missing values for template placeholder(s): …` | Provide every discovered placeholder in `data` — list them with `docs_template_get`. |
| Download returns `410` | Link expired or hit `max_downloads`. Regenerate the file. |
| Download returns `401` (needs a code) | Authenticated links require the original `?code`. It is shown once and is not recoverable — regenerate if lost. |
| PDF layout doesn't match my Word/PPTX template | Expected — PDF is a content re-render (pdf-lib), not a template conversion, and isn't offered for template render output. See `DOCUMENTATION.md`. |
| `/signup` returns `503` / `signup: off` in `/health` | `SENDGRID_API_KEY` (and a verified `MAIL_FROM`) not set. Set the secret; verify the sender in SendGrid. |
| Signup email never arrives / send fails | `MAIL_FROM` isn't a SendGrid-verified sender, or the key lacks Mail-Send scope. |
| Claude can't add the connector / `unknown resource` | Register the `/mcp` URL in the gateway's `resources.ts` (with the `docs.rw` scope) and redeploy the gateway. |
| OAuth login can't finish (`login not fully configured`) | `DELEGATION_SECRET` unset or ≠ the gateway's value. Set the shared secret on this server — never a fresh one. |
| `structuredContent` empty in your client | Older MCP client — read the `text` content (same JSON). |

---

## Appendix — Tool quick reference

11 tools, all prefixed `docs_`. Grouped by role (all defined in
`src/tools/registry.ts`); "Model A" = fill fixed `{tags}`, "Model B" = pick layouts
from a `.pptx` master.

### Document creation (3)

| Tool | Purpose |
|---|---|
| `docs_word_create` | Word `.docx` from `blocks[]` (headings, paragraphs, bullet/numbered lists, tables, page breaks); optional PDF |
| `docs_powerpoint_create` | PowerPoint `.pptx` from `slides[]` (title, bullets, speaker notes); optional PDF |
| `docs_excel_create` | Excel `.xlsx` from `sheets[]` (optional header columns + data rows); optional PDF |

### Templates — Model A (4)

| Tool | Purpose |
|---|---|
| `docs_template_create` | Store a designer-authored `.docx`/`.pptx`/`.xlsx` template (base64 bytes); returns discovered `{placeholders}` |
| `docs_template_list` | List the caller's stored templates with their placeholders |
| `docs_template_get` | One template's metadata + placeholder list by `template_id` |
| `docs_template_render` | **Fill** a template's `{tags}` with `data` → finished native file + download link (no PDF) |

### Decks — Model B (2)

| Tool | Purpose |
|---|---|
| `docs_deck_inspect` | Read a `.pptx` master's slide master → its layout catalog (layout name + fields + what each is for) |
| `docs_deck_create` | Build a new deck by choosing a layout per slide; branding/theme inherited from the master; unlimited slides |

### Files (1)

| Tool | Purpose |
|---|---|
| `docs_file_get` | Look up a previously created file (owner-scoped) → metadata, expiry, download counts, fresh link |

### Admin (1)

| Tool | Purpose |
|---|---|
| `docs_admin_user_create` | **Admin key only** — provision a user and mint a per-user `docs_…` API key (shown once) |
