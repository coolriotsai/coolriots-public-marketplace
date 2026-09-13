# talentlms — User & Integration Guide

How to set up the TalentLMS MCP server and drive it from an agent workflow (a
Learning-Ops Digital Employee, a Claude session, or a BeX OpCode). For the
tool-by-tool reference — endpoints, payloads, per-call auth fields, and gotchas —
see [README.md](./README.md); for architecture and maintenance notes see
[CLAUDE.md](./CLAUDE.md).

> **This server is a thin, stateless wrapper over the TalentLMS API.** It stores
> no learner data and no upstream credentials. The agent supplies the TalentLMS
> account to act on (per call or via a configured default) and carries all state;
> the server just translates MCP tool calls into TalentLMS v2 (and, where v2 has
> gaps, legacy v1) API requests.

---

## 1. What this server is (and is not)

| It **does** | It **does not** do |
|---|---|
| Manage TalentLMS users (list/search, get, create, update, delete) | Store any TalentLMS credentials or learner records |
| Manage courses (list, get with progress, create, delete, SSO goto, custom fields) | Hold session/enrolment state between calls — the agent carries it |
| Enrol / unenrol users and read per-course completion + score | Author course content or grade learners |
| Trigger password resets and pull portal-wide statistics | Decide *who* should be onboarded or *what* they should take — that's the agent |

The division is deliberate: **agent judgement in (which account, which learner,
which course), deterministic API calls out, no state retained on the server.**

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://talentlms.besca.app/mcp` |
| **Service** | `talentlms-mcp-server` (Cloudflare Worker; prod name `talentlms-mcp-server-prod`) |
| **Transport** | MCP over Streamable HTTP (JSON-RPC 2.0) |
| **Inbound auth** | `Authorization: Bearer <TALENTLMS_MCP_KEY>` — gates *who may call this MCP server* |
| **Upstream creds** | TalentLMS `api_key` + `domain`, passed **per tool call** (or defaulted from `TALENTLMS_API_KEY` / `TALENTLMS_DOMAIN`) |
| **Health** | `GET https://talentlms.besca.app/health` (open, no auth) |
| **Tools** | 18 (`talentlms_*`) — users, courses, enrolments, portal stats |
| **State** | none — stateless, zero retention; no upstream credentials stored |
| **Version** | `2.0.0` — reported by `/health` as `version` (+ `commit`, `builtAt`); source of truth is `package.json`. See [VERSIONING.md](../../docs/VERSIONING.md) |
| **Wraps** | TalentLMS v2 API (`/api/v2`), with legacy v1 fallbacks for user/course progress |

> **Tool count note:** the registry (`src/tools/registry.ts`) loads **18** tools.
> `README.md` / `CLAUDE.md` still say "17" — that count predates
> `talentlms_get_courses_progress`. The registry is the source of truth.

---

## 3. Two different credentials — do not confuse them

This is the single most important thing to get right. There are **two** secrets,
and they answer two different questions:

| Credential | Answers | Where it lives | How it's used |
|---|---|---|---|
| **`TALENTLMS_MCP_KEY`** (inbound MCP Bearer key) | *Who is allowed to call this MCP server?* | Cloudflare Worker secret on **this** server | Sent by the client as `Authorization: Bearer <key>`. Checked at `/mcp`. Wrong/missing → HTTP `401`. |
| **`api_key` + `domain`** (upstream TalentLMS credentials) | *Which TalentLMS account does the call act on?* | Passed per tool call, or defaulted from `TALENTLMS_API_KEY` / `TALENTLMS_DOMAIN` | Forwarded upstream as `X-API-Key` to `https://<domain>.talentlms.com/api/v2`. Wrong → TalentLMS returns an auth error. |

In one sentence: **`TALENTLMS_MCP_KEY` is the front door to this MCP server;
`api_key`/`domain` is the TalentLMS account the server acts on for you.** They are
independent — a valid MCP key does not grant any TalentLMS access, and a valid
TalentLMS key won't get you past the MCP front door.

- `TALENTLMS_MCP_KEY` is **optional in dev** (unset = open mode) and **required in
  production**. `GET /health` reports `"auth":"bearer"` when it's set, `"open"`
  when it isn't.
- `TALENTLMS_API_KEY` / `TALENTLMS_DOMAIN` are **optional fallbacks** so callers can
  omit `api_key` / `domain` on every call. If you don't configure them, every tool
  call must include `api_key` and `domain`.

---

## 4. Setup — pick your integration path

### 4.1 Set / rotate the inbound MCP Bearer key

Production `/mcp` is Bearer-gated by `TALENTLMS_MCP_KEY`, a secret on the Worker.
Store it in your credential vault. To issue or rotate keys (comma-separate multiple
for rotation / per-client):

```bash
cd servers/talentlms
npx wrangler secret put TALENTLMS_MCP_KEY --env production
# paste: key1,key2   (any listed key is accepted; remove one to revoke it)
```

`GET /health` reports `"auth":"bearer"` once a key is set. No redeploy is needed
after changing the secret.

### 4.2 Provide the upstream TalentLMS credentials

Two options — you can mix them:

- **Per call (recommended, multi-tenant):** include `api_key` and `domain` in every
  tool call. `domain` may be a subdomain (`acme`) or full host
  (`acme.talentlms.com`). This is the right choice when one MCP deployment serves
  several TalentLMS portals.
- **Configured default (single tenant):** set the fallbacks so callers can omit them:

  ```bash
  cd servers/talentlms
  npx wrangler secret put TALENTLMS_API_KEY   # the TalentLMS account key (secret)
  # TALENTLMS_DOMAIN is a plain var — set in wrangler.toml [vars] or via the dashboard
  ```

  `api_key` is a **secret** (use `wrangler secret put`); `domain` is a non-secret
  `var`. A per-call `api_key` / `domain` always overrides the default.

### 4.3 As a raw MCP endpoint (any MCP client)

```json
{
  "mcpServers": {
    "talentlms": {
      "type": "http",
      "url": "https://talentlms.besca.app/mcp",
      "headers": { "Authorization": "Bearer <TALENTLMS_MCP_KEY>" }
    }
  }
}
```

The `Authorization` header carries the **inbound** key. The **upstream** TalentLMS
`api_key` / `domain` are supplied in each tool's arguments (or via the configured
default) — never in this header.

> **Claude plugin:** there is currently **no** `.claude-plugin/plugin.json` in this
> server, so `/plugin install talentlms` is not yet available. Use the raw MCP
> endpoint config above (or the BeX paths below). If a plugin is added later, install
> it with `/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers` then
> `/plugin install talentlms`, supplying the Bearer key via the plugin's MCP
> `headers` config.

### 4.4 In BeX Mind (OpCode tool step)

Register an L1 MCP connection (bex-server CRUD or the AI-Lab "MCP Builder" tab):

```jsonc
{
  "connection_name": "TalentLMS",
  "server_url": "https://talentlms.besca.app/mcp",
  "transport":  "streamable_http",
  "timeout_ms": 30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" }
}
```

The **inbound** key value goes in **BeX Vault** under
`mcp.<connection_id>.bearer_token` (not in L1). The **upstream** TalentLMS `api_key`
should also live in Vault and be wired into the tool step's inputs — keep it out of
plaintext L1 config. Reference a tool in an OpCode step:

```jsonc
{
  "id": "onboard_user", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "talentlms", "tool_name": "talentlms_create_user" },
  "inputs": {
    "domain":  "@vault.talentlms.domain",
    "api_key": "@vault.talentlms.api_key",         // upstream account key from Vault
    "name":    "@crm.output.first_name",
    "surname": "@crm.output.last_name",
    "login":   "@crm.output.login",
    "email":   "@crm.output.email",
    "password": "@input.temp_password",
    "deactivation_date": "@crm.output.contract_end"
  }
}
```

Read outputs downstream via OEL, e.g. `@onboard_user.output.id`.

### 4.5 In BeX Ops (source connector)

```
POST /api/v1/bexo/config/source/connect  { "source_type": "mcp", "url": "https://talentlms.besca.app/mcp" }
```

BeX runs `tools/list` and auto-drafts one Capability per tool. Supply the inbound
Bearer key in the connection's auth config, and wire `api_key` / `domain` as inputs
(or configure the Worker defaults) so drafted Capabilities can call upstream.

### 4.6 Verify setup

```bash
# 1. Health (open, no auth) — confirms the server is up and whether inbound auth is on
curl -s https://talentlms.besca.app/health
# → {"status":"ok","server":"talentlms-mcp","auth":"bearer","time":"..."}

# 2. A real tool call — lists users for one portal (dedup check by email)
curl -s -X POST https://talentlms.besca.app/mcp \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <TALENTLMS_MCP_KEY>' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"talentlms_list_users",
                 "arguments":{"domain":"acme","api_key":"<TALENTLMS_API_KEY>","email":"jane@example.com"}}}'
```

Note the two keys in that one command: the **Bearer** header is the MCP key; the
`api_key` in `arguments` is the TalentLMS account key. If the Bearer key is wrong you
get HTTP `401` before the call reaches TalentLMS; if the `api_key` is wrong the call
reaches TalentLMS and comes back with an upstream auth error.

---

## 5. The agent workflow — how to drive it

The tools are atomic building blocks; the agent sequences them. The canonical flow
is **CRM-triggered onboarding**, but the same pieces cover offboarding and progress
reporting.

```
 CRM / HR event ─────────────────────────────────────────────────────────────┐
 (new hire, new    │  AGENT (judgement): decide who, which course, what dates  │
  client, renewal) │                                                           │
                   └───────────────────────────────────────────────────────────┘
                                     │
   1. Dedup check    talentlms_list_users  (by email — one v1 lookup)
                     └─► exists? reuse the id. new? ──►
   2. Create         talentlms_create_user  (name/surname/login/email/password
                                             + optional deactivation_date)
   3. Assign         talentlms_enroll_user  (user_id + course_id)
   4. (optional) SSO talentlms_goto_course  (one-time deep link into the course)
   5. Check progress talentlms_get_course_progress  (completion_status + score)
                     talentlms_get_user_courses      (all courses for one user)
   6. Offboard       talentlms_update_user (set deactivation_date; status required)
                     or talentlms_unenroll_user / talentlms_delete_user
```

**Golden rules for the agent:**
1. **Always dedup before create.** `talentlms_create_user` does **not** dedupe — it
   will happily create a second account. Call `talentlms_list_users` with `email`
   first (a single fast v1 lookup); reuse the id if it exists.
2. **`status` is mandatory on update.** `talentlms_update_user` is rejected without
   `status`, even when you only want to move a `deactivation_date`. Read the current
   status (e.g. from `talentlms_get_user`) and pass it back.
3. **Pass plain URLs for redirects.** `redirect_url` (password reset) and
   `logout_redirect` / `course_completed_redirect` (goto course) are base64-encoded
   for you — do not pre-encode.
4. **Deletes are permanent.** `talentlms_delete_user` and `talentlms_delete_course`
   are irreversible on TalentLMS. Prefer deactivation (a dated `update_user`) for
   users where you may need history.
5. **Carry the account context.** The server keeps no state — every call needs
   `api_key` + `domain` (or the configured default) and the ids from prior calls.

---

## 6. Reading tool results

Every result is a JSON object returned in **`structuredContent`** (and a text copy).
Shapes to expect:

- **List/search** (`talentlms_list_users`) → `{ count, total, source, users: [...] }`.
  The `email` fast path returns just the matched user (or `count: 0`).
- **Progress** (`talentlms_get_course_progress`, `talentlms_get_user_courses`,
  `talentlms_get_course`) → per-user `completion_status`, `completion_percentage`,
  `completed_on`, `enrolled_on`, `total_time`. Several of these read the **legacy v1
  API** because v2 omits enrolled-user progress — treat v1 as a documented stopgap.
- **Bodyless success** (delete, password reset, some enrols) → `{ success: true,
  status }`. TalentLMS returns 204 with no body; the client normalises it.
- **Statistics** (`talentlms_get_statistics`) → portal-wide counts (users, courses,
  categories, groups, branches).
- In BeX/OEL, address fields directly, e.g. `@onboard_user.output.id` or
  `@progress.output.completion_status`.

If your client shows `structuredContent` empty, read the `text` content — it's the
same JSON.

## 7. Error handling for the agent

| Situation | What you get | Agent should |
|---|---|---|
| Wrong / missing **inbound** MCP key | HTTP `401`, JSON-RPC error `-32001` "Unauthorized" | fix the `Authorization: Bearer` header (this is `TALENTLMS_MCP_KEY`, not the TalentLMS key) |
| Wrong / missing **upstream** `api_key` or `domain` | Tool result carries a TalentLMS auth/permission error | fix `api_key` / `domain` (or the configured default) — the call *did* reach TalentLMS |
| TalentLMS validation error (e.g. duplicate login, bad date) | Tool result with the upstream error message | correct the payload and retry; for duplicates, dedup with `talentlms_list_users` |
| Missing required argument | JSON-RPC `-32602` | supply the argument (e.g. `status` on update) and retry |
| Unknown tool name | `Unknown tool: <name>` / JSON-RPC `-32601` | correct the tool name |
| `status` missing on update | TalentLMS rejects the PATCH | fetch current status and include it |

The classic failure mode is **confusing the two keys** — a `401` means the *MCP*
key is wrong; an *upstream* auth error means the *TalentLMS* `api_key` is wrong.

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `401 Unauthorized` on every call | Missing/incorrect `Authorization: Bearer` header, or the MCP key was rotated out. This is `TALENTLMS_MCP_KEY` — **not** the TalentLMS `api_key`. |
| Calls pass auth but TalentLMS rejects them | The **upstream** `api_key` / `domain` is wrong or points at the wrong portal. Check the `api_key` in the tool *arguments* (or the `TALENTLMS_API_KEY` default), not the Bearer header. |
| "It worked in dev, 401 in prod" | Dev runs **open** (no `TALENTLMS_MCP_KEY` set); prod requires it. Set the Bearer header for prod. |
| Duplicate accounts created | `create_user` doesn't dedupe — always `list_users` by `email` first. |
| Update rejected | `status` is required on `update_user`; include it even when only changing dates. |
| `list_users` returns only some users | v2 is paginated — filter by `email`/`login` for dedup, or pass `fetch_all: true` to page through everyone. |
| `status: inactive` course query comes back empty | The v2 catalog list may surface only active courses — pass explicit `course_ids` for known inactive courses. |
| Redirect URL looks double-encoded | Don't pre-encode — pass plain URLs; the server base64-encodes them. |
| `structuredContent` empty in your client | Older MCP client — read the `text` content (same JSON). |

---

## Appendix — Tool quick reference

18 tools, all prefixed `talentlms_`. Grouped as they appear in the registry
(`src/tools/atomic/{users,courses,enrollments,portal}.ts`).

### Users (7)

| Tool | Method | Purpose |
|---|---|---|
| `talentlms_list_users` | GET | List / search accounts; `email` fast path for dedup before create |
| `talentlms_get_user` | GET | Get one account by id |
| `talentlms_create_user` | POST | Create an account (does **not** dedupe) |
| `talentlms_update_user` | PATCH | Update an account (`status` required) — e.g. move `deactivation_date` |
| `talentlms_delete_user` | DELETE | Permanently delete an account |
| `talentlms_get_user_courses` | GET (v1) | Courses assigned to a user, with progress |
| `talentlms_reset_user_password` | POST | Send a password-reset request (by `login`) |

### Courses (7)

| Tool | Method | Purpose |
|---|---|---|
| `talentlms_list_courses` | GET | List all courses (dashboard) |
| `talentlms_get_course` | GET (v1) | One course + all enrolled users' progress |
| `talentlms_get_courses_progress` | GET (v1 ×N) | Bulk course info + all users' progress; `course_ids` batch / `status` filter / `max` cap |
| `talentlms_create_course` | POST | Create a course |
| `talentlms_delete_course` | DELETE | Permanently delete a course |
| `talentlms_goto_course` | GET | One-time SSO goto URL into a course |
| `talentlms_get_course_custom_fields` | GET | List course custom-field definitions |

### Enrolments & progress (3)

| Tool | Method | Purpose |
|---|---|---|
| `talentlms_get_course_progress` | GET | A user's completion status + score in a course (`user_id`, `course_id`) |
| `talentlms_enroll_user` | POST | Enrol a user into a course |
| `talentlms_unenroll_user` | DELETE | Remove a user's enrolment (`{user_id, course_id}` in the body) |

### Portal (1)

| Tool | Method | Purpose |
|---|---|---|
| `talentlms_get_statistics` | GET | Platform-wide stats (users, courses, categories, groups, branches) |
