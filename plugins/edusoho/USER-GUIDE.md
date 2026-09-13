# edusoho — User & Integration Guide

How to set up the EduSoho MCP server and drive it from an agent workflow (a
Learning-Ops Digital Employee, a Claude session, or a BeX OpCode). It wraps the
[EduSoho](https://www.edusoho.com) (阔知网校) LMS REST API — catalogue, syllabus,
enrolment, learning progress, certificates, item-bank exercises, VIP membership,
and gated commerce. For the tool-by-tool reference — endpoints, payloads, and
per-tool gotchas — see [DOCUMENTATION.md](./DOCUMENTATION.md) and
[README.md](./README.md); for credential custody and provisioning see
[MULTI-TENANCY.md](./MULTI-TENANCY.md); for architecture and maintenance notes see
[CLAUDE.md](./CLAUDE.md).

> **This server is a multi-tenant wrapper over the EduSoho API that holds custody
> of each school's credentials.** Unlike a stateless wrapper, it stores — encrypted
> in Cloudflare KV — one EduSoho username/password per tenant, mints the upstream
> session token itself, and keeps spend counters and a commerce audit trail. The
> agent supplies only the *inbound* Bearer token; the school, the identity, and the
> credentials are bound to that token and are **never** tool inputs. Each Bearer
> token is one EduSoho account, on one school, with one set of scopes.

---

## 1. What this server is (and is not)

| It **does** | It **does not** do |
|---|---|
| Browse the catalogue — categories, course sets, courses, classrooms, channels | Store EduSoho credentials in tool arguments or plaintext vars (they live encrypted in KV, bound to the token) |
| Read syllabus, tasks, reviews, rosters, certificates, and item-bank exercises | Act as the human the agent is chatting with — every `me_*`/enrol/order acts as *the token's* account |
| Enrol / unenrol, report learning events, and read your own progress (`write` scope) | Author course content, grade learners, or decide *who* to enrol — that's the agent |
| Quote, order, and pay through EduSoho's gateways (`commerce` scope), behind signed confirm tokens and spend caps | Advertise commerce/marketing tools to a token that lacks those scopes — they are hidden, not just refused |
| Report which school, identity, plugins, and scopes a token has (`edusoho_system_capabilities`) | Provide a single-tenant plaintext fallback — without KV + `TOKEN_ENC_KEY`, `/mcp` returns 503 |

The division is deliberate: **agent judgement in (which course, which learner id,
whether to buy), deterministic API calls out, credentials and spend policy held by
the server — not the agent.**

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://edumcp001.besca.app/mcp` (header-less clients: `POST https://edumcp001.besca.app/mcp/k/<token>`) |
| **Service** | `edusoho-mcp-server` (Cloudflare Worker; prod name `edusoho-mcp-server-prod`) |
| **Transport** | MCP over Streamable HTTP (JSON-RPC 2.0) |
| **Inbound auth** | `Authorization: Bearer edus_…` — a **per-tenant** token (one token = one school + one identity + one scope set), minted via the admin API |
| **Admin auth** | `Authorization: Bearer <EDUSOHO_ADMIN_KEY>` — Worker secret gating `/admin/*` provisioning only |
| **Upstream creds** | EduSoho username + password, held **encrypted in KV** (AES-GCM), bound to the tenant. The server mints the upstream `X-Auth-Token` via `POST /api/tokens` (HTTP Basic). Never a tool input. |
| **Health** | `GET https://edumcp001.besca.app/health` (open, no auth) |
| **Tools** | 61 (`edusoho_*`) — scope-filtered per token: read-only 47 · +write 52 · +commerce 58 · +marketing 61 |
| **State** | **stateful, multi-tenant** — KV holds tenant records (until deleted), encrypted creds, cached sessions (6 h), capability probes (24 h), spend counters (48 h), commerce audit (90 d) |
| **Version** | `1.0.0` — read from `version` in `GET /health` (see [VERSIONING.md](../../docs/VERSIONING.md)) |
| **Wraps** | EduSoho REST API v2 (`Accept: application/vnd.edusoho.v2+json`); target schools EduSoho **21.x+** |

> **Version note:** `/health` reports `version: "1.0.0"`, sourced from the
> hand-maintained `SERVER_VERSION` constant in `src/server/mcp.ts`, which currently
> **matches** `package.json` (`1.0.0`). This departs from [VERSIONING.md](../../docs/VERSIONING.md)
> in two ways: the version is not yet derived from `package.json` via `gen-version.mjs`,
> and `/health` omits `protocolVersion`, `commit`, and `builtAt`. It does add
> `env`, `mode`, `auth`, `admin`, `ready`, `tools`, `upstream`, and `retention`.
> `<confirm: whether the SERVER_VERSION constant should be migrated to the shared
> gen-version stamping before the next release>`

---

## 3. Three things to get right before you start

These are the mistakes users make first. Get them straight and everything else
follows.

### 3.1 Your token *is* an EduSoho user account

EduSoho has **no** service-level API key. Auth is `POST /api/tokens` with HTTP
Basic, and the useful endpoints are `/me/*`. So every `edusoho_me_*` tool, every
enrolment, and every order acts as *the account this token is bound to* — **not**
as whichever human the agent is chatting with.

"Enrol me in this course" enrols the **service account**, not the end user. For
per-learner action, ask the administrator for **one token per learner**. Always run
`edusoho_system_capabilities` first to see which identity you are acting as.

### 3.2 Course set ≠ course — you enrol in a *course*

| Term | Chinese | What it is |
|---|---|---|
| **Course set** | 课程 | The marketed product — one title, one cover, one category |
| **Course** (teaching plan) | 教学计划 | A schedule *inside* the set — its own price, tasks, and students |

**You enrol in a course, not a course set.** Picking the wrong id is the single most
common failure mode. The bridge is `edusoho_course_set_courses(course_set_id)`,
which returns the `course_id` values you use for syllabus, enrolment, tasks, and
progress.

### 3.3 Commerce is gated — the agent cannot talk its way past it

Money-moving tools (`commerce`/`marketing` scope) are protected by two mechanisms
that do not rely on the agent behaving well:

1. **Scope filtering.** A token without `commerce` is **never told those tools
   exist** — the registry (`src/tools/registry.ts`) strips them from `tools/list`.
   You cannot be prompt-injected into calling a tool you cannot see. Dispatch
   re-checks, so a stale client tool list changes nothing.
2. **Signed confirm tokens.** The `quote → create → pay` chain is *enforced*: each
   step refuses without the prior step's `confirm_token` (an HMAC over
   `{stage, tenant, target, amount, expiry}`, keyed by `TOKEN_ENC_KEY`, expiring in
   10 minutes). It cannot be forged, reused across tenants, or applied to a
   different item or amount.

Behind those: per-order and daily **spend caps** (an unparseable amount is
*refused*, never waved through), a **pay password** held in encrypted custody
(never a tool input), and a **90-day audit trail** at
`GET /admin/tenants/:id/audit` that records refusals as well as charges.

---

## 4. Setup — pick your integration path

### 4.1 Get / rotate your inbound token

There is no shared inbound key to `wrangler secret put`. Instead, **each school gets
its own Bearer token**, minted by whoever holds the admin key (`EDUSOHO_ADMIN_KEY`,
a Worker secret). As an end user you *ask the administrator* for a token; the admin
calls below are shown so you know what to request.

Provision a school and mint its first token (admin only):

```bash
curl -s -X POST https://edumcp001.besca.app/admin/tenants \
  -H "Authorization: Bearer $EDUSOHO_ADMIN_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"name":"Acme School","base_url":"https://school.example.com",
       "username":"svc_mcp","password":"…",
       "identity_label":"MCP service account",
       "scopes":{"read":true,"write":true,"commerce":false,"marketing":false}}'
```

The response returns the Bearer token **once** — it cannot be recovered, only
re-minted. Store it in your credential vault. Rotate (add another token for the same
tenant) with:

```bash
curl -s -X POST https://edumcp001.besca.app/admin/tenants/<id>/tokens \
  -H "Authorization: Bearer $EDUSOHO_ADMIN_KEY"
```

Ask for the **least scope your workflow needs**: `read`/`write` are the norm;
`commerce` and `marketing` are off by default and should stay off unless purchasing
is the point.

### 4.2 Provide upstream EduSoho credentials

You do **not** pass EduSoho credentials on tool calls. The username + password are
supplied **once, at provisioning** (the `username`/`password` fields above), stored
AES-GCM-encrypted in KV, and used by the server to mint the upstream session token.
To rotate them (or fix a wrong password, or change scopes/caps), the admin uses:

```bash
curl -s -X PATCH https://edumcp001.besca.app/admin/tenants/<id> \
  -H "Authorization: Bearer $EDUSOHO_ADMIN_KEY" \
  -H 'Content-Type: application/json' \
  -d '{"password":"<new-password>"}'
```

The cached session is dropped automatically on a PATCH, so the next call re-mints
against the new values. The pay password (for the `Coin` gateway) is set the same
way and is likewise never a tool input.

### 4.3 As a Claude plugin

A `.claude-plugin/plugin.json` exists (plugin name **`edusoho`**), so:

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install edusoho
```

The plugin's `mcpServers` entry points at `https://edumcp001.besca.app/mcp` but
ships **no** `Authorization` header — supply your per-tenant Bearer token in the
plugin's MCP `headers` config (or, for header-less clients, use the `/mcp/k/<token>`
path form). Treat a path-form URL as the secret it contains: it shows up in logs and
history.

### 4.4 As a raw MCP endpoint (any MCP client)

```json
{
  "mcpServers": {
    "edusoho": {
      "type": "http",
      "url": "https://edumcp001.besca.app/mcp",
      "headers": { "Authorization": "Bearer edus_…" }
    }
  }
}
```

The `Authorization` header carries the **inbound** per-tenant token. The **upstream**
EduSoho credentials are not here and not in any tool argument — they are bound to the
token in KV.

### 4.5 In BeX Mind (OpCode tool step)

Register an L1 MCP connection (bex-server CRUD or the AI-Lab "MCP Builder" tab):

```jsonc
{
  "connection_name": "EduSoho",
  "server_url": "https://edumcp001.besca.app/mcp",
  "transport":  "streamable_http",
  "timeout_ms": 30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" }
}
```

The **inbound** token value goes in **BeX Vault** under
`mcp.<connection_id>.bearer_token` (not in L1). There is nothing else to wire — the
EduSoho credentials live server-side, so tool steps never carry a school, username,
or password. Reference a tool in an OpCode step:

```jsonc
{
  "id": "enroll_learner", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "edusoho", "tool_name": "edusoho_course_enroll" },
  "inputs": {
    "course_id": "@catalog.output.course_id"        // the *course* id, not the course-set id
  }
}
```

Every tool publishes an `outputSchema`, so downstream steps bind fields via OEL
directly, e.g. `@enroll_learner.output.id` — no JSON parsing. List results use one
envelope: `{ items, count, total, offset, limit, has_more, next_offset, truncated }`.

### 4.6 In BeX Ops (source connector)

```
POST /api/v1/bexo/config/source/connect  { "source_type": "mcp", "url": "https://edumcp001.besca.app/mcp" }
```

BeX runs `tools/list` and auto-drafts one Capability per tool. Supply the inbound
Bearer token in the connection's auth config. Because the token's scopes filter
`tools/list`, a `read`/`write` token drafts only the non-commerce Capabilities —
grant `commerce` before connecting if purchasing Capabilities are wanted.

### 4.7 Verify setup

```bash
# 1. Health (open, no auth) — confirms the server is up, configured, and how many tools it carries
curl -s https://edumcp001.besca.app/health
# → {"status":"ok","server":"edusoho-mcp","version":"1.0.0","env":"production",
#    "mode":"multi-tenant","auth":"per-tenant-bearer","admin":"enabled","ready":true,
#    "tools":61,"upstream":"EduSoho REST API (Accept: application/vnd.edusoho.v2+json)","time":"..."}

# 2. A real tool call — always call this first: it tells you who your token acts as
curl -s -X POST https://edumcp001.besca.app/mcp \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer edus_…' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"edusoho_system_capabilities","arguments":{}}}'
```

`ready: false` in `/health` means the Worker has no KV namespace or no
`TOKEN_ENC_KEY` — `/mcp` will 503 until the operator fixes it. A `401` on the tool
call means the Bearer token is unknown or revoked.

---

## 5. The agent workflow — how to drive it

The tools are atomic building blocks; the agent sequences them. The canonical flow
is **find → enrol → report progress**, with an optional gated **purchase** branch.

```
 Request (a learner, a course to take, a report to run)
        │  AGENT (judgement): which course, which identity, whether to buy
        ▼
 0. Orient        edusoho_system_capabilities   ← ALWAYS FIRST
                  └─► school, identity, plugins, scopes, remaining spend budget
 1. Find          edusoho_category_tree(group_code="course")   → category_id
                  edusoho_course_set_search(title, category_id) → course_set_id
                  edusoho_course_set_courses(course_set_id)     → course_id  ← enrollable unit
 2. Inspect       edusoho_course_overview(course_id)
                  └─► course + syllabus + reviews + roster + (your) progress, one call
 3. Enrol (write) edusoho_course_enroll(course_id)     (or edusoho_classroom_enroll)
 4. Report        edusoho_course_items(course_id)              → task ids
    progress      edusoho_task_get(course_id, task_id)         → the activity
    (write)       edusoho_learning_event_report(course_id, task_id, event="doing"|"finish",
                                                last_time=<unix seconds>)
                  edusoho_me_course_progress(course_id)        → % complete, next task

 ── optional, commerce scope only ─────────────────────────────────────────────
 P1. edusoho_setting_get(type="payment")            → which gateways actually work
 P2. edusoho_purchase_quote(target_type, target_id) → quote + confirmation.confirm_token
 P3. ── show the human the price, get approval ──
 P4. edusoho_order_create(target_type, target_id,
        confirm_token=<confirmation.confirm_token>,
        confirm_amount=<confirmation.payable>)       → order.sn + pay_confirmation
 P5. edusoho_trade_create(gateway, order_sn=<order.sn>,
        confirm_token=<pay_confirmation.confirm_token>,
        confirm_amount=<pay_confirmation.payable>)    → CHARGES
```

**Golden rules for the agent:**
1. **Call `edusoho_system_capabilities` first, every session.** It answers every
   "why doesn't this tool exist / why did that 404" question up front: your identity,
   your scopes, which optional plugins (VIP, discount, points) the school has, and how
   much spend budget is left.
2. **Enrol in a *course*, never a course set.** Resolve `course_set_id` →
   `course_id` with `edusoho_course_set_courses` first. A course-set id where a course
   id is wanted is the classic mistake.
3. **`event="finish"` has side effects — don't fire it speculatively.** It may issue a
   certificate and unlock later tasks. Report `"doing"` for progress; `"finish"` only
   when the task is genuinely complete.
4. **Copy `payable` back exactly, as a string.** Do not reformat, round, or convert
   currency between purchase steps. Steps P4/P5 refuse a mismatched amount. A
   confirmation expires after 10 minutes — if it does, **re-quote** (the price may have
   changed), don't reuse the old token.
5. **On `session_refreshed_retry_required`, re-issue the same call.** A write whose
   session expired mid-flight is **not** retried automatically (to avoid duplicating
   it) — you must repeat it once.
6. **You carry no credentials, but you do carry ids.** The school and account are
   server-side; every call still needs the ids from prior calls (`course_id`,
   `task_id`, `order.sn`, the confirm tokens).

---

## 6. Reading tool results

Every result is a JSON object returned in **`structuredContent`** (with a text copy
in `content`). Shapes to expect:

- **Lists** use one envelope: `{ items, count, total, offset, limit, has_more,
  next_offset, truncated }`. Read **`has_more`** for completeness — never infer it from
  `total`, which is `null` for endpoints that return a bare array. `truncated: true`
  means a cap or the time budget stopped the walk early; `next_offset` says where to
  resume.
- **Composites** (`edusoho_course_overview`, `edusoho_me_dashboard`,
  `edusoho_purchase_quote`) bundle several sections. On a partial fetch, read
  **`partial`** — each failed section names its reason. An empty `partial` means
  everything was fetched, so absence is real absence.
- **Purchase steps** return the next `confirm_token` plus a `payable` amount to echo
  forward (`confirmation` → `pay_confirmation` → `charged`).
- **Business failures** come back as `isError: true` results carrying prose **and** a
  branchable `structuredContent.error.reason` (see §7) — not JSON-RPC errors. Only
  genuine protocol violations (unknown tool, missing required arg) are JSON-RPC errors.
- In BeX/OEL, address fields directly, e.g. `@enroll_learner.output.id` or
  `@progress.output.completion_percentage`.

If your client shows `structuredContent` empty, read the `text` content — it's the
same JSON.

## 7. Error handling for the agent

Business failures arrive as `isError` results with a `structuredContent.error.reason`
you can branch on:

| `reason` | What you get | Agent should |
|---|---|---|
| `not_configured` | No school bound to this token | Operator issue — the token has no tenant record |
| `scope_denied` | Your token lacks the tool's scope | Ask the administrator to grant it (`PATCH /admin/tenants/:id`) |
| `resource_not_found` | No such course/classroom/order | Check the id — and that you used a *course* id where one was wanted |
| `api_not_found` | Endpoint absent on this school | Usually a version gap — check `edusoho_system_capabilities` → `school.version` |
| `unauthenticated` | EduSoho rejected the stored credentials | Tell the operator; the server already tried re-minting |
| `session_refreshed_retry_required` | Session expired mid-write | **Re-issue the same call** — it was not retried automatically |
| `rate_limited` | The school is throttling | Back off; do not fan out further |
| `confirmation_required` | Missing/expired/mismatched purchase confirmation | Re-run the quote tool named in the message |
| `spend_cap_exceeded` | Over this token's order or daily cap | A human must place it, or the cap must be raised |
| `order_error` | EduSoho refused the purchase (balance, coupon, password…) | Read the hint; **never** blindly retry |
| Wrong / missing **inbound** token | HTTP `401`, JSON-RPC error `-32001` "Unauthorized" | Fix the `Authorization: Bearer` header — the token is unknown or revoked |
| Unknown tool name | `Unknown tool: <name>` / JSON-RPC `-32601` | Correct the tool name (or the scope hid it) |
| Missing required argument | JSON-RPC `-32602` | Supply the argument and retry |

The classic failure mode is **using a course-set id where a course id is wanted** —
it surfaces as `resource_not_found`, not an auth error.

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `/health` says `ready: false` | Worker has no KV namespace or no `TOKEN_ENC_KEY`. Operator issue; `/mcp` returns 503. |
| `503` on `/mcp` with "Server misconfigured" | Same as above — this server has **no** single-tenant fallback; KV + `TOKEN_ENC_KEY` are required. |
| `401` on every call | The Bearer token is unknown or was revoked. Tokens are shown once at provisioning and cannot be recovered — re-mint via `POST /admin/tenants/:id/tokens`. |
| Everything returns `api_not_found` | Either `base_url` is wrong, or the school is older than the endpoints called. Check `edusoho_system_capabilities` → `school.version` (target 21.x+). |
| Everything returns `upstream_error` / HTTP 500 with a `traceId` | The school's WAF is rejecting requests. Give the `traceId` to the school's admin — it's their trace, not ours. |
| `error code: 526` or a TLS failure | The school's certificate does not cover the host in `base_url`. Check apex vs `www.` and re-provision with the valid host — a certificate issued only for `www.example.edu` will fail when `base_url` is the bare apex `example.edu`, and vice versa. |
| `identity.auth_blocked: true` | EduSoho rejected the stored credentials; the server short-circuits for 60 s to avoid locking the account. Operator fixes the password via `PATCH /admin/tenants/:id`. |
| A tool you expected is missing from `tools/list` | Your token lacks its scope — by design, out-of-scope tools are not advertised. Check `edusoho_system_capabilities` → `scopes`. |
| A composite returned partial data | Read `partial` — each failed section names its reason. Empty `partial` = everything fetched. |
| `gateway: "Coin"` is refused | No pay password stored for this connection. It's never a tool input; the operator sets it via `PATCH /admin/tenants/:id`. |
| Purchase step refuses with `confirmation_required` | The confirm token is missing, expired (>10 min), or the amount was reformatted. Re-quote and echo `payable` back exactly. |
| `structuredContent` empty in your client | Older MCP client — read the `text` content (same JSON). |

---

## Appendix — Tool quick reference

61 tools, all prefixed `edusoho_`, grouped as they load in the registry
(`src/tools/registry.ts`; atomic groups under `src/tools/atomic/*`, composites under
`src/tools/composite/composites.ts`). The advertised subset depends on the token's
scopes: **read-only 47 · +write 52 · +commerce 58 · +marketing 61**. Scope markers:
ᵂ `write` · ᶜ `commerce` · ᴹ `marketing`.

### Start here (1)

| Tool | Purpose |
|---|---|
| `edusoho_system_capabilities` | **Call first.** Which school, which identity, which plugins, which scopes, remaining spend budget |

### Identity & my stuff (5)

| Tool | Purpose |
|---|---|
| `edusoho_me_profile` | The token account's profile |
| `edusoho_me_enrollments_list` | Courses the token account is enrolled in |
| `edusoho_me_membership_get` | The token account's membership record |
| `edusoho_me_wallet` | The token account's wallet balance |
| `edusoho_user_lookup` | Look up a user by id / nickname |

### Catalogue (5)

| Tool | Purpose |
|---|---|
| `edusoho_category_tree` | The category tree for a group (`course`, `classroom`, …) |
| `edusoho_course_set_search` | Search course sets (the marketed products) |
| `edusoho_course_set_get` | One course set by id |
| `edusoho_course_set_courses` | **The bridge:** the courses (teaching plans) inside a course set → `course_id` |
| `edusoho_channel_list` | List catalogue channels |

### Courses (10)

| Tool | Purpose |
|---|---|
| `edusoho_course_search` | Search courses (teaching plans) directly |
| `edusoho_course_get` | One course by id |
| `edusoho_course_items` | The course syllabus — chapters and task ids |
| `edusoho_course_trial_task` | The free trial task for a course |
| `edusoho_review_list` | Reviews for a course |
| `edusoho_course_member_list` | The course roster |
| `edusoho_course_enroll` ᵂ | Enrol the token account into a course |
| `edusoho_course_unenroll` ᵂ | Remove the token account's enrolment |
| `edusoho_favorite_list` | The token account's favourited courses |
| `edusoho_favorite_manage` ᵂ | Add / remove a favourite |

### Learning (3)

| Tool | Purpose |
|---|---|
| `edusoho_task_get` | One task (activity) by id |
| `edusoho_learning_event_report` ᵂ | Report a learning event (`doing`/`finish`); `finish` may issue a certificate |
| `edusoho_me_course_progress` | The token account's % complete + next task in a course |

### Classrooms (5)

| Tool | Purpose |
|---|---|
| `edusoho_classroom_search` | Search classrooms |
| `edusoho_classroom_get` | One classroom by id |
| `edusoho_classroom_courses` | The courses bundled in a classroom |
| `edusoho_classroom_enroll` ᵂ | Enrol the token account into a classroom |
| `edusoho_classroom_marketing_enroll` ᴹ | Marketing-driven classroom enrolment |

### Item-bank exercises (3)

| Tool | Purpose |
|---|---|
| `edusoho_exercise_get` | One item-bank exercise by id |
| `edusoho_exercise_modules` | The modules within an exercise |
| `edusoho_exercise_member_list` | Members of an exercise |

### Storefront & certificates (4)

| Tool | Purpose |
|---|---|
| `edusoho_goods_get` | A storefront goods record |
| `edusoho_goods_component_get` | A goods component (spec / SKU detail) |
| `edusoho_certificate_search` | Search certificates |
| `edusoho_certificate_get` | One certificate by id |

### VIP (4)

| Tool | Purpose |
|---|---|
| `edusoho_vip_level_list` | VIP levels offered by the school |
| `edusoho_vip_catalog_search` | Search the VIP-included catalogue |
| `edusoho_vip_user_get` | A user's VIP record |
| `edusoho_me_vip_status` | The token account's VIP status |

### Site, content & utilities (12)

| Tool | Purpose |
|---|---|
| `edusoho_setting_get` | A site setting block (e.g. `payment`, `consult`, `ugc`) |
| `edusoho_notification_list` | The token account's notifications |
| `edusoho_announcement_list` | Site announcements |
| `edusoho_article_search` | Search articles |
| `edusoho_article_get` | One article by id |
| `edusoho_article_category_list` | Article categories |
| `edusoho_discount_get` | A discount campaign by id |
| `edusoho_info_collect_event_get` | An information-collect event |
| `edusoho_info_collect_form_get` | An information-collect form |
| `edusoho_captcha_create` | Create a captcha challenge |
| `edusoho_captcha_verify` | Verify a captcha answer |
| `edusoho_sms_request` ᴹ | Request an SMS (marketing) |

### Commerce (6)

| Tool | Purpose |
|---|---|
| `edusoho_order_preview` ᶜ | Preview an order (read-only pricing) |
| `edusoho_order_create` ᶜ | Create an order (needs the quote's `confirm_token`) → `pay_confirmation` |
| `edusoho_trade_create` ᶜ | Pay for an order (needs the order's `confirm_token`) — **charges** |
| `edusoho_payment_legacy_create` ᶜ | Legacy payment path for schools < 8.2.0 |
| `edusoho_coupon_list` ᶜ | List available coupons |
| `edusoho_coupon_issue` ᴹ | Issue a coupon to the account (marketing) |

### Composites (3)

| Tool | Purpose |
|---|---|
| `edusoho_course_overview` | One course + syllabus + reviews + roster + (your) progress, in one call |
| `edusoho_me_dashboard` | Session opener — profile, courses, classrooms, wallet, coupons, notifications |
| `edusoho_purchase_quote` ᶜ | Read-only price quote → `confirmation.confirm_token` (moves nothing) |
