# wecom-provider — User & Integration Guide

How to run the multi-tenant WeCom (WeChat Work / 企业微信) MCP server and drive it from an agent
workflow (a BeX Digital Employee, a Claude session, or a BeX OpCode). One deployment serves **many
customer organisations**: each customer creates their **own self-built WeCom app**, you onboard it
once, and that customer's agent then sends/reads messages in *their* org via a per-tenant Bearer key.

For the tool-by-tool reference see [DOCUMENTATION.md](./DOCUMENTATION.md); to wire inbound reads and
the relay see [CALLBACK-GUIDE.md](./CALLBACK-GUIDE.md); for the design decision see
[STRATEGY.md](./STRATEGY.md).

---

## 1. Mental model

There are **two roles**, both resolved from the inbound `Authorization: Bearer` on `/mcp`:

| Role | Key | Can call | Purpose |
|---|---|---|---|
| **Admin (you / PPICtech)** | `PROVIDER_ADMIN_KEY` | `wecom_admin_*` | Onboard customers, mint/revoke per-tenant keys, check status. |
| **Tenant (a customer's agent)** | a per-tenant key you issue | the 5 business tools | Send/publish/read/directory **scoped to that customer's org only**. |

A **tenant = one customer's self-built WeCom app**. The customer creates it in their own WeCom admin
and gives you its CorpID / AgentID / Secret (+ optional callback keys). You store those **encrypted**;
the customer's agent never sees them and never names another org — a tenant key only ever touches its
own org, so cross-tenant access is structurally impossible.

## 2. Why this shape (not a WeCom "服务商" app)

WeCom does not permit overseas / HK / Macau / Taiwan entities to become third-party service
providers, so the one-click marketplace model is unavailable to a Singapore provider. This "managed
self-built" model needs no service-provider status: each customer's own self-built app is the unit of
access, and you provide the managed BeX/agent integration on top. Full history in
[STRATEGY.md](./STRATEGY.md).

## 3. Quick facts

| | |
|---|---|
| **Endpoint** | `https://wcpmcp001.besca.app/mcp` (intended prod domain; until bound, the deployed env's `…workers.dev/mcp`) |
| **Service** | `wecom-provider-mcp-server` (Worker; staging `…-staging`, prod `…-prod`) |
| **Transport** | MCP over Streamable HTTP (JSON-RPC 2.0) |
| **Inbound auth** | `Authorization: Bearer <key>` — admin key or a per-tenant key |
| **Server secrets** | `TOKEN_ENC_KEY` (at-rest AES-GCM), `PROVIDER_ADMIN_KEY`, `WECOM_EGRESS_KEY` |
| **Per-customer creds** | supplied via `wecom_admin_add_tenant`, stored AES-GCM encrypted in KV — never env/config |
| **State** | KV `STORE` (tenant records, bearer index) + a per-tenant `TenantBuffer` DO (token cache, rate limiter, inbound buffer) |
| **Outbound** | via the fixed-IP HK relay `wecom-egress.besca.app` (IP `47.82.68.105`) |
| **Guardrails** | broadcasts need `confirm_broadcast=true`; per-tenant rate limit `SEND_RATE_PER_MIN` (default 20) |

## 4. Onboarding a customer (the core workflow)

**Prerequisites (the customer does):** create a self-built app in *their* WeCom admin; note CorpID /
AgentID / Secret (+ callback Token/AESKey for inbound); add relay IP `47.82.68.105` to *their* Trusted
IP. Only onboard **verified** customer orgs.

**You (admin):**
```json
{ "name": "wecom_admin_add_tenant",
  "arguments": { "tenant_id":"acme", "name":"ACME Pte Ltd",
    "corpid":"ww...", "agentid":1000002, "secret":"<secret>",
    "callback_token":"<token>", "callback_aeskey":"<43-char>", "verified_ack":true } }
```
→ returns a **per-tenant Bearer** + a **callback URL** (`…/wecom/cb/acme`). Give the Bearer to that
customer's BeX/agent; give them the callback URL to paste into their app (see
[CALLBACK-GUIDE.md](./CALLBACK-GUIDE.md) for the one-time relay route + verification).

Check it: `wecom_admin_tenant_status { "tenant_id":"acme" }` → `access_token_ok:true` means creds +
Trusted IP are good.

## 5. Driving the business tools (a customer's agent)

Connect with the tenant Bearer:
```jsonc
{ "mcpServers": { "wecom": { "type": "http", "url": "https://<host>/mcp",
    "headers": { "Authorization": "Bearer <tenant key>" } } } }
```

Send a message (to specific members):
```json
{ "name":"wecom_message_send", "arguments":{ "touser":"zhangsan|lisi", "content":"Reminder: 9am." } }
```

Markdown / news card, directory lookups, and reading replies work the same as the single-org `wecom`
server — see [DOCUMENTATION.md](./DOCUMENTATION.md). **Recipients are org members** (`touser` userids,
`toparty` dept ids, `totag` tag ids) inside the app's visible range.

### Broadcasts are guarded
Sending to `@all`, a whole department, or a tag requires `confirm_broadcast: true` — a deliberate
guard against accidental mass sends that trip WeCom's anti-spam. Prefer explicit userids.
```json
{ "name":"wecom_message_send", "arguments":{ "touser":"@all", "content":"All-hands 4pm", "confirm_broadcast":true } }
```

## 6. Staying un-banned (important)

The self-built model is safe when you follow these — the earlier test-org ban was a fresh **unverified**
org doing an immediate `@all` API blast, not a property of self-built apps:

1. **Onboard only WeCom-verified customer orgs** (`verified_ack:true`).
2. **No day-one broadcasts** — start with a few explicit recipients, ramp gently.
3. The **per-tenant rate limit** (20/min default) is a backstop; keep real volume sensible.
4. Message members who expect it (the app is in their org, in scope).

## 7. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `401 Unauthorized` on `/mcp` | Missing/unknown Bearer. Admin key or a valid tenant key required. |
| "needs a tenant Bearer" | You called a business tool with the admin key — use a per-tenant key. |
| "Broadcast blocked (ban-safety)" | Add `confirm_broadcast:true`, or target explicit userids. |
| "Rate limit hit" | You exceeded `SEND_RATE_PER_MIN` for that tenant — slow down / batch. |
| Send returns **60020** | That customer hasn't added `47.82.68.105` to their org's Trusted IP. |
| Send returns **301002 / 48002** | Missing app scope or interface license in that customer's org. |
| "WeCom upstream unreachable via relay" | The HK relay is down — restart Caddy (`sudo systemctl restart caddy`). |
| `wecom_messages_get` empty | Customer's callback not configured, or no one has messaged the app. |

## 8. Operations

- **Rotate a tenant key:** `wecom_admin_issue_key { tenant_id }` (issues a new one); revoke old via
  `wecom_admin_revoke_key { bearer }`.
- **Offboard a customer:** `wecom_admin_remove_tenant { tenant_id }` (deletes stored creds).
- **List customers:** `wecom_admin_list_tenants`.
- **Relay:** one shared HK box; keep Caddy running (`systemctl enable caddy` so it survives reboots).
