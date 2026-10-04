# whatsapp — User & Integration Guide

How to set up the WhatsApp Cloud API MCP server and drive it from an agent workflow
(a messaging Digital Employee, a Claude session, a BeX OpCode, or a plain backend). For
the tool-by-tool reference see [DOCUMENTATION.md](./DOCUMENTATION.md); for the multi-number
model see [MULTI-TENANCY.md](./MULTI-TENANCY.md); for customer self-onboarding see
[EMBEDDED-SIGNUP.md](./EMBEDDED-SIGNUP.md); for connecting a client and turning on real-time
push see [CALLBACK-GUIDE.md](./CALLBACK-GUIDE.md). New to WhatsApp? Start with
[README.md](./README.md).

> **This is a stateless relay, not a system of record.** The Worker stores **no**
> WhatsApp tokens; each call carries the number's credentials in `X-WA-*` request headers,
> so one deployment serves unlimited numbers. The only server-side state is a transient
> per-number inbound-event buffer — your app persists its own delivery log.

---

## 1. What this server is (and is not)

| It **does** (the relay) | It **does not** do (your app / Meta) |
|---|---|
| Wrap the WhatsApp Cloud API (Meta Graph) as 18 MCP tools | Store any WhatsApp access token or per-number config |
| Send text / template / media / interactive + bulk campaigns | Own message-template content — Meta's WABA is the source of truth |
| Receive Meta's webhook and buffer inbound + statuses per number | Persist your delivery log or be the system of record |
| Track delivery/read by `wamid`; thread a conversation | Query message status from Meta (there is no such API — hence the buffer) |
| Onboard customers' own numbers via branded Embedded Signup | Approve templates, or lift messaging limits (Meta does) |

The division is the whole design: **the relay is credential-free and multi-tenant; the
caller supplies per-number credentials at call time and owns all durable state.**

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://wamcp001.besca.app/mcp` |
| **Service** | `whatsapp-mcp-server` (Cloudflare Worker; `--env production` → `whatsapp-mcp-server-prod`, `--env staging` → `whatsapp-mcp-server-staging`) |
| **Transport** | MCP over HTTP (JSON-RPC 2.0); one request → one JSON response |
| **Inbound auth** | `Authorization: Bearer <key>` — checked against the `WA_API_KEY` secret (comma-separated list for rotation); gates *use of the relay* |
| **Per-call credentials** | `X-WA-Access-Token` (every tool), `X-WA-Phone-Number-Id` (send/read/events/callback tools), `X-WA-WABA-Id` (template tools) — forwarded to Graph, never stored |
| **Health** | `GET https://wamcp001.besca.app/health` (open, no auth) |
| **Webhook** | `https://wamcp001.besca.app/webhook` (Meta: `GET` verify / `POST` events) |
| **Onboarding host** | `https://bextraining-wa.ppictech.com/` (Embedded Signup) + `/privacy`, `/terms`, `/data-deletion` — same Worker |
| **Tools** | 18 (`whatsapp_*`, namespaced `whatsapp_<domain>_<action>`) |
| **State** | none for credentials; a per-number `EventBuffer` Durable Object (binding `EVENTS`) buffers inbound messages + statuses + echoes, ~30 days (`EVENT_RETENTION_DAYS`) |
| **Multi-tenancy** | single deployment, unlimited numbers — routed by `X-WA-Phone-Number-Id` (outbound) / `phone_number_id` (inbound) |
| **Version** | `1.0.0` — from `package.json`, the single source of truth per [VERSIONING.md](../../docs/VERSIONING.md); the MCP `initialize` `serverInfo.version` reports the same. `GET /health` does **not** yet expose a `version` field, so read the version from the `initialize` handshake. |

---

## 3. The two-layer auth model — the gateway key is not enough

This is the single most important thing to get right. Unlike a simple wrapper, this relay
takes **two independent** credentials, and they answer two different questions:

| Credential | Answers | Where it lives | How it's used |
|---|---|---|---|
| **`WA_API_KEY`** (gateway Bearer key) | *Who is allowed to call this relay?* | Cloudflare Worker secret on **this** server | Sent as `Authorization: Bearer <key>` on every `/mcp` call. Wrong/missing → HTTP `401 {"error":"Unauthorized"}` before the call reaches Meta. |
| **`X-WA-*` headers** (per-number WhatsApp credentials) | *Which WhatsApp number does the call act on?* | Passed per call as request headers; **never** stored | Forwarded to Meta Graph and forgotten. Missing → tool error `Missing required header(s): X-WA-...`; invalid token → Graph `190`. |

In one sentence: **the gateway key is the front door to the relay; the `X-WA-*` headers are
the WhatsApp number the relay acts on for you.** A valid gateway key grants **no** access to
any specific number, and a valid WhatsApp token won't get you past the gateway. Which headers
a call needs:

| Header | Value | Needed by |
|---|---|---|
| `X-WA-Access-Token` | A WhatsApp **System User token** (recommended; non-expiring) or a temporary token | every tool that hits Graph |
| `X-WA-Phone-Number-Id` | The Phone Number ID you send **from** | send / read / events / callback tools |
| `X-WA-WABA-Id` | The WhatsApp Business Account ID | template tools only |

> The callback tools (`whatsapp_callback_*`) touch the event buffer, not Graph, so they need
> only the gateway key **and** `X-WA-Phone-Number-Id` — no `X-WA-Access-Token`.

To serve a **second number**, send another set of `X-WA-*` headers (a second MCP server block)
against the **same** URL — the deployment is shared, no redeploy.

---

## 4. Setup — pick your integration path

### 4.1 Get / rotate the gateway (Bearer) key

Production `/mcp` is Bearer-gated. The key is the `WA_API_KEY` secret on the Cloudflare
Worker; store it in your credential vault. To issue or rotate keys (comma-separate multiple
for rotation / per-client):

```bash
cd servers/whatsapp
npx wrangler secret put WA_API_KEY --env production
# paste: key1,key2   (any listed key is accepted; remove one to revoke it)
```

`GET /health` reports `"auth":"bearer"` when a key is set. If `WA_API_KEY` is unset, `/mcp`
is open — **dev only**. No redeploy is needed after changing the secret.

### 4.2 Provide a number's per-call credentials (onboard a number)

The gateway key alone does **not** let you send — each call must also carry the target
number's `X-WA-*` headers (see §3). You obtain those three identifiers + a token one of two ways:

- **Your own number, end-to-end** (Business Portfolio → Meta App → add number → payment →
  System User token → webhook → connect → test → go Live): follow
  [SETUP-NEW-NUMBER.md](./SETUP-NEW-NUMBER.md). You end up with three identifiers + a token
  that become the four headers above. No Worker redeploy — adding a number is a Meta-side +
  client-config task.
- **Customers' own numbers, at scale** (Tech Provider): the branded **Embedded Signup** page
  at `https://bextraining-wa.ppictech.com/` lets a customer authorize via a Meta popup; the
  Worker exchanges the code → token, subscribes the app to their WABA, best-effort registers
  the number, and hands you `{access_token, phone_number_id, waba_id}` (forwarded to
  `ONBOARD_WEBHOOK_URL` or returned). Those three become that customer's `X-WA-*` headers. See
  [EMBEDDED-SIGNUP.md](./EMBEDDED-SIGNUP.md). Statelessness is preserved — the Worker stores
  no tokens.

### 4.3 As a Claude plugin (fastest for a Claude/DE session)

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install whatsapp
```

Registers the hosted endpoint (`https://wamcp001.besca.app/mcp`) and loads the
`whatsapp-cloud-api` skill (auth model, ID formats, 24h-window rules, error meanings). The
plugin registers the endpoint, but your MCP client must still supply the gateway key **and**
the per-number `X-WA-*` headers via its MCP `headers` config (below).

### 4.4 As a raw MCP endpoint (any MCP client)

```json
{
  "mcpServers": {
    "whatsapp": {
      "type": "http",
      "url": "https://wamcp001.besca.app/mcp",
      "headers": {
        "Authorization": "Bearer <gateway-key>",
        "X-WA-Access-Token": "<system-user-token>",
        "X-WA-Phone-Number-Id": "317208648139791",
        "X-WA-WABA-Id": "320628277792999"
      }
    }
  }
}
```

For stdio clients, wrap the same URL + headers with `mcp-remote` (see
[CALLBACK-GUIDE.md](./CALLBACK-GUIDE.md) §4 and [PLUGIN.md](./PLUGIN.md)).

### 4.5 In BeX Mind (OpCode tool step)

Register an L1 MCP connection (bex-server CRUD or the AI-Lab "MCP Builder" tab). Note the
**extra credential headers** beyond the Bearer token:

```jsonc
{
  "connection_name": "WhatsApp",
  "server_url": "https://wamcp001.besca.app/mcp",
  "transport":  "streamable_http",
  "timeout_ms": 30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" },
  "extra_headers": {
    "X-WA-Access-Token":     "<ref: mcp.<connection_id>.wa_token>",
    "X-WA-Phone-Number-Id":  "317208648139791",
    "X-WA-WABA-Id":          "320628277792999"
  }
}
```

The gateway key and the WhatsApp token go in **BeX Vault** (not in L1). Reference a tool in an
OpCode step:

```json
{
  "id": "send_reminder", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "whatsapp", "tool_name": "whatsapp_messages_send_template" },
  "inputs": { "to": "@input.phone", "template_name": "course_reminder",
              "body_params": ["@input.name", "@input.course", "@input.start_date"] }
}
```

Read outputs downstream via OEL, e.g. `@send_reminder.output.messages[0].id` (the `wamid`).

### 4.6 In BeX Ops (source connector)

```
POST /api/v1/bexo/config/source/connect  { "source_type": "mcp", "url": "https://wamcp001.besca.app/mcp" }
```

BeX runs `tools/list` and auto-drafts one Capability per tool. Supply the gateway key and the
`X-WA-*` headers on the connector so discovery and calls authenticate.

### 4.7 Verify setup

```bash
curl -s https://wamcp001.besca.app/health
# → {"status":"ok","server":"whatsapp-mcp","instance":"bextraining","env":"production",
#    "auth":"bearer","webhook":"signature-validated",
#    "retention":"events-only (cap 200000)","embedded_signup":"configured","time":"..."}

# Sample send (a real number has no hello_world — use an APPROVED template):
curl -s -X POST https://wamcp001.besca.app/mcp \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $WA_API_KEY" \
  -H "X-WA-Access-Token: $WA_TOKEN" \
  -H "X-WA-Phone-Number-Id: 317208648139791" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{
        "name":"whatsapp_messages_send_text",
        "arguments":{"to":"6592970121","body":"Hello"}}}'
```

Note the two credentials in that one command: the **Bearer** header is the gateway key; the
`X-WA-Access-Token` is the WhatsApp number's token. A wrong Bearer key gets HTTP `401` before
the call reaches Meta; a wrong/missing `X-WA-*` header surfaces as a tool error. For a
programmatic "upload CSV → remind → track" backend flow (no LLM required), see
[FRONTEND-INTEGRATION.md](./FRONTEND-INTEGRATION.md).

---

## 5. The webhook — how inbound events arrive

The **same** Worker is the Meta webhook receiver. Inbound messages and delivery/read/failed
statuses are buffered per number and read back with tools — you never poll Meta.

### 5.1 Verification setup (once per number)

1. **App Dashboard → WhatsApp → Configuration → Webhook → Edit**.
2. **Callback URL:** `https://wamcp001.besca.app/webhook`
3. **Verify token:** the server's `WA_VERIFY_TOKEN` value.
4. **Verify and save** — Meta calls `GET /webhook`; the Worker echoes `hub.challenge` when
   `hub.verify_token` equals `WA_VERIFY_TOKEN` (else `403`).
5. Under **Webhook fields → Manage**, **Subscribe** to **`messages`** (covers inbound + statuses).

Set the `WA_APP_SECRET` secret to the app's Meta App Secret so the `X-Hub-Signature-256` HMAC
on each `POST /webhook` is validated (`401` on mismatch; unsigned = accept-all, dev only). All
numbers can point at the **same** `/webhook` URL — routing is by `phone_number_id`.

```bash
npx wrangler secret put WA_VERIFY_TOKEN --env production   # also typed into Meta
npx wrangler secret put WA_APP_SECRET   --env production   # validates webhook signatures
```

### 5.2 How events are buffered and read (pull vs push)

Meta posts `entry[].changes[].value`; the Worker routes each change to the `EventBuffer`
Durable Object named by `value.metadata.phone_number_id`, so every number gets an isolated
buffer automatically (no credentials in it). Two delivery models:

- **Pull (default):** the buffer holds inbound **messages**, per-`wamid` **statuses**, and
  Business-App **echoes**; read them with `whatsapp_events_get`, `whatsapp_messages_get_status`,
  and `whatsapp_messages_get_conversation`.
- **Push:** register a callback with `whatsapp_callback_register { url, secret? }` and the DO
  POSTs each change `{ phone_number_id, field, value, forwarded_at }` to your endpoint in real
  time — still buffering it, so a missed push is recoverable by polling. If you pass `secret`,
  each POST carries `X-MCP-Signature-256: sha256=<hmac>` (verify before trusting). Delivery is
  best-effort / fire-and-forget (no retry). `whatsapp_callback_get` / `_unregister` inspect /
  revert. One callback per number. Full walkthrough (register, verify the signature, handle
  media): [CALLBACK-GUIDE.md](./CALLBACK-GUIDE.md).

Retention is time-based (`EVENT_RETENTION_DAYS`, default **30**) with an `EVENT_RETENTION`
count backstop; cleanup runs hourly. This is working memory — **status is only available via
webhook** (WhatsApp has no status query API), so pull it promptly and persist your own log.

---

## 6. How to drive it — typical flows

The tools mirror the `whatsapp-cloud-api` skill. The one rule that trips everyone up: the
**24-hour window** — free-form `send_text` / `send_media` / `send_interactive` only deliver
inside 24h of the recipient's last message (Graph `131047` otherwise); to **initiate**, send an
**approved template**.

### 6.1 Send a template (cold start)

```
1. whatsapp_templates_get { name }           → discover the variables (NAMED key or position)
2. whatsapp_messages_send_template { to, template_name, language,
     named_body_params | body_params }       → returns a wamid (accepted, not delivered)
3. whatsapp_messages_get_status { wamids }    → sent → delivered → read
```

Prefer **NAMED** templates (`{{name}}`): `templates_get` reveals the actual variable names, so
the app fills `named_body_params` with **no hard-coded position map**. `named_body_params`
takes precedence over `body_params` if both are passed. A template you `create` returns
`PENDING`; poll `whatsapp_templates_list` until `APPROVED` before sending.

### 6.2 Bulk send + track delivery (a campaign)

```
1. whatsapp_messages_send_template_bulk { template_name, language,
     recipients: [{ to, named_body_params?, language?, biz_opaque_callback_data? }] }  (≤250/call)
       → { total, sent, failed, results: [{to, wamid} | {to, error}] }
2. Persist the {to → wamid} map in YOUR store, keyed by course run.
3. whatsapp_messages_get_status { wamids: [...] } a few minutes later
       → resend to everyone whose status !== 'read'
```

Chunk larger runs caller-side (max 250/call); mind the 24h **messaging tier** (unique
recipients/24h); `#130429` / `#131048` are retryable. Pass `biz_opaque_callback_data`
(e.g. `run42:learner7`) on any send and it's echoed back on the status — match a status to your
own record without a separate wamid→learner map.

### 6.3 Send an image-header template (image catalog)

For a template whose header is an **image**, the image must be supplied on **every** send. Store
your branded images once in the **image catalog**, then pick one by key:

```
1. whatsapp_media_library_put { key, data_base64, content_type }   → stored; returns public URL
     (or reuse an existing one — whatsapp_media_library_list)
2. whatsapp_messages_send_template { to, template_name, language,
     body_params | named_body_params, header_image: "<key>" }      → returns a wamid
```

`header_image` is a catalog key; the server resolves it to its public `/media/<key>` URL for
WhatsApp to fetch. Instead of a key you may pass `header_image_link` (any public image URL) or
`header_image_id` (a Cloud API media id). In `send_template_bulk`, set `header_image` once for the
whole run (or per recipient). The image is chosen **per send**, so one template can go out with
different images. (Available on instances configured with a media bucket — e.g. `bexcustomer`.)

### 6.4 Read a conversation thread

`whatsapp_messages_get_conversation { contact }` merges **inbound** messages with **outbound
echoes** — human-agent replies sent from the WhatsApp Business App on a **coexistence** number
(delivered via the `smb_message_echoes` webhook), time-ordered. Omit `contact` for recent
activity across all contacts.

> **Note:** messages your app sends via the **API** are **not** echoed back — log those
> yourself and merge them in. To receive the Business-App echoes, subscribe to
> **`smb_message_echoes`** on the coexistence number.

---

## 7. Reading tool results

Tool results come back as MCP `content` text containing the raw Graph JSON (or the relay's own
shape for buffer/status/conversation tools). On a tool-level failure, `isError` is `true` and
the text is the upstream error. Fields to watch:

- **`messages[0].id`** — the `wamid...`. A send returning a `wamid` means **accepted for
  delivery**, not delivered. Persist it.
- **`whatsapp_messages_get_status` → `statuses[]`** — `{ wamid, recipient, status, sent_at?,
  delivered_at?, read_at?, played_at?, failed_at?, errors?, pricing?, conversation?,
  biz_opaque_callback_data?, recipient_type?, participant? }`. `status` is the latest of
  `sent`/`delivered`/`read`/`played`/`failed`; per-status timestamps are preserved.
- **`whatsapp_events_get` → `events[]`** — `{ received_at, metadata, contacts, message }` for
  inbound messages.
- **`whatsapp_templates_get` → `versions[].variables[]`** — each `{ ref, example }`; `ref` is
  the NAMED key or position number — feed it straight into `named_body_params` / `body_params`.
- In BeX/OEL, address fields directly, e.g. `@send.output.messages[0].id`.

Over HTTP the tool's return object is a JSON string in `result.content[0].text`; parse it (see
[FRONTEND-INTEGRATION.md](./FRONTEND-INTEGRATION.md) §2).

## 8. Error handling for the agent

Tool errors are MCP `content` with `isError: true`; upstream Graph failures are surfaced
verbatim as `Graph API <status>: <body>`.

| Situation | What you get | Agent should |
|---|---|---|
| Missing/invalid gateway key | HTTP `401 {"error":"Unauthorized"}` | fix the `Authorization: Bearer` credential (this is `WA_API_KEY`, not the WhatsApp token) |
| Missing credential header | tool error `Missing required header(s): X-WA-...` | supply the `X-WA-*` header |
| Token expired / invalid / "could not be decrypted" | Graph `190` | refresh `X-WA-Access-Token` (use a System User token); check it wasn't truncated |
| Free-form text outside the 24h window | Graph `131047` | send an approved template instead |
| `hello_world` on a real number | Graph `131058` | create + use a real `APPROVED` template |
| Recipient not on the allowed list | Graph `131030` | add the recipient under API Setup, or go Live |
| Template not approved / parameter mismatch | Graph `132xxx` | check `status` and the `body_params` count |
| No payment method on the WABA | send `accepted` then fails `131042` | add billing on the WABA (SETUP-NEW-NUMBER §6) |
| Rate / messaging-tier limit | `#130429` / `#131048` | back off and retry (retryable) |
| Invalid parameter | Graph `100` | check arguments and IDs |
| Missing required argument / wrong tool name | JSON-RPC `-32602` / `-32601` | supply the argument / correct the tool name |
| Webhook verify token mismatch / bad signature | `403` / `401` on `/webhook` | fix `WA_VERIFY_TOKEN` / `WA_APP_SECRET` for this app |

## 9. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `Missing required header(s): X-WA-...` | The MCP client isn't sending that header — add the per-number `X-WA-*` header(s). |
| `401` on every `/mcp` call | Missing/incorrect `Authorization: Bearer`, or the gateway key was rotated out of `WA_API_KEY`. This is `WA_API_KEY` — **not** the WhatsApp token. |
| Number "not registered" / `phone_get_info` shows `ON_PREMISE` / `DISCONNECTED`; inbound never arrives | Number is still in SME/coexistence mode — delete the Business-app account and **relink to the Business Platform**; judge readiness by `status: CONNECTED` + `throughput.level: STANDARD` (SETUP-NEW-NUMBER §4C). |
| Webhook "Verify and save" fails | `WA_VERIFY_TOKEN` mismatch, or the server isn't reachable. |
| Webhook saved but no events on a known-good number | WABA's subscribed-apps list is empty → `POST /{waba_id}/subscribed_apps` once; or not subscribed to `messages`; or the app is in **Development** mode (only app-role senders get webhooks) → go Live. |
| `401` on webhook `POST` | `WA_APP_SECRET` is wrong or for a different Meta App. |
| Coexistence echoes missing from a thread | Subscribe to `smb_message_echoes`; and remember API-sent messages are never echoed — merge them from your own log. |
| Template stuck `PENDING` / `REJECTED` | Approval is async (seconds–hours); only `APPROVED` can be sent. `REJECTED` → revise wording/category and recreate. |
| Can't recreate a just-deleted template | Deleting a `PENDING` template locks that name+language for **>1 min** — wait, then recreate. |
| Callback registered but nothing arrives | Your endpoint must be public HTTPS and return `2xx` fast; pushes aren't retried — reconcile via polling `whatsapp_events_get`. Confirm with `whatsapp_callback_get`. See [CALLBACK-GUIDE.md](./CALLBACK-GUIDE.md) §9. |
| `structuredContent`/`content` empty in your client | Read `result.content[0].text` — it's the JSON payload. |

---

## Appendix — Tool quick reference

All 18 tools are namespaced `whatsapp_<domain>_<action>`. Headers per call: every Graph-facing
tool needs `X-WA-Access-Token`; send/read/events/callback tools also need `X-WA-Phone-Number-Id`;
template tools also need `X-WA-WABA-Id` (callback tools need only `X-WA-Phone-Number-Id`).

| Domain | Tool | Purpose |
|---|---|---|
| Send | `whatsapp_messages_send_text` | Free-form text (only inside the 24h window) |
| Send | `whatsapp_messages_send_template` | Send an approved template — starts conversations; positional or named params |
| Send | `whatsapp_messages_send_template_bulk` | Send a template to a **list** (≤250); per-recipient `wamid`/error |
| Send | `whatsapp_messages_send_media` | Send image / document / video / audio / sticker (`link` or `media_id`) |
| Send | `whatsapp_messages_send_interactive` | Reply buttons (≤3) or a list menu |
| Send | `whatsapp_messages_mark_read` | Mark an inbound message read (blue ticks) |
| Track | `whatsapp_messages_get_status` | Latest delivery/read status by `wamid` (+ pricing, biz_opaque, participant) |
| Inbound | `whatsapp_events_get` | Pull buffered **inbound** messages for a number |
| Inbound | `whatsapp_messages_get_conversation` | Thread for a contact: inbound + Business-App agent echoes, time-ordered |
| Media | `whatsapp_media_get` | Resolve a media id → metadata + short-lived download URL |
| Image catalog | `whatsapp_media_library_put` | Store an image (base64) for image-header templates; returns its public `/media/<key>` URL |
| Image catalog | `whatsapp_media_library_list` | List stored catalog images (key, size, type, URL) |
| Image catalog | `whatsapp_media_library_delete` | Remove a catalog image by key |
| Push | `whatsapp_callback_register` | Register a push callback (POST each change to your URL) |
| Push | `whatsapp_callback_get` | Show the current callback (url, has_secret, registered_at) |
| Push | `whatsapp_callback_unregister` | Remove the callback, revert to polling |
| Templates | `whatsapp_templates_list` | List templates on the WABA (status/category/components) |
| Templates | `whatsapp_templates_get` | Inspect one template across languages — discover its variables |
| Templates | `whatsapp_templates_create` | Submit a new template for approval (positional or named) |
| Templates | `whatsapp_templates_delete` | Delete a template (all language versions) |
| Number | `whatsapp_phone_get_info` | Number health / quality rating / messaging tier |
