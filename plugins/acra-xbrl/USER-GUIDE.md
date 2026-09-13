# acra-xbrl — User & Integration Guide

How to set up the ACRA Singapore XBRL MCP server and drive it from an agent
workflow (an XBRL-filing Digital Employee, a Claude session, or a BeX OpCode).
For the tool-by-tool reference see [DOCUMENTATION.md](./DOCUMENTATION.md); for
architecture and maintenance see [CLAUDE.md](./CLAUDE.md); for the Claude plugin
install see [PLUGIN.md](./PLUGIN.md); for the server overview see
[README.md](./README.md).

> **This produces a filing package for review, not a filed return.** The agent
> reads the financial statements and decides the concept mapping; the server does
> deterministic taxonomy lookup, validation, generation and packaging; a human
> reviews the mapping table before generation, and ACRA's BizFinx portal performs
> the authoritative validation at upload.

---

## 1. What this server is (and is not)

| It **does** (deterministic) | It **does not** do (agent + human) |
|---|---|
| Serve taxonomy ground truth — concept search, statement structure, requirements | Read or OCR the FS document, extract figures |
| Pre-flight validate (mandatory elements, enums, calc arcs, balance equation, date/UEN sanity) | Decide which taxonomy concept a line item maps to |
| Generate the XBRL 2.1 instance XML from tagged facts | Judge low-confidence mappings or ambiguous line items |
| Package `instance.xbrl` + validation report + summary into a zip | Approve or upload the filing to BizFinx |

The division is the whole design: **AI does the semantic mapping, the server does
deterministic taxonomy/validation/packaging, a human approves at the gate.**

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://xbrlmcp001.besca.app/mcp` |
| **Download endpoint** | `POST https://xbrlmcp001.besca.app/package` → raw `application/zip` bytes |
| **Service** | `acra-xbrl-mcp-server` (Cloudflare Worker; prod name `acra-xbrl-mcp-server-prod`, staging `acra-xbrl-mcp-server-staging`); MCP identity `acra-xbrl-mcp-server` |
| **Transport** | MCP over HTTP (JSON-RPC 2.0); `POST /mcp` (`tools/list`, `tools/call`) |
| **Inbound auth** | `Authorization: Bearer <XBRL_API_KEY>` on `/mcp` and `/package` (Cloudflare secret `XBRL_API_KEY`) — gates *who may call this server*. Wrong/missing → HTTP `401 {"error":"Unauthorized"}` |
| **Upstream creds** | none — the agent supplies `entity` + `facts` directly; the server calls no third-party API and holds no upstream credentials |
| **Health** | `GET https://xbrlmcp001.besca.app/health` (open, no auth) |
| **Tools** | 8 (`xbrl_*`), pure functions of their inputs — plus additive Pilotage tools (`pilotage_*`; see the Appendix) |
| **State** | none — stateless, zero retention; no KV/R2/D1/DO bindings; the agent carries filing state |
| **Version** | `1.0.0` — from `package.json` (the single source of truth per [VERSIONING.md](../../docs/VERSIONING.md)); also reported as the MCP `serverInfo.version` on `initialize` |
| **Taxonomy** | official ACRA Taxonomy 2026, Simplified XBRL (`TaxonomyVersion = Simplified_XBRL_2026_v1.0`); template `sg-sim` |
| **Deploy status** | **Built — production custom domain pending** (see §2.1). Test against staging. |
| **Staging** | `https://acra-xbrl-mcp-server-staging.philip888.workers.dev` `<confirm: workers.dev host follows the standard account-subdomain pattern; not separately documented for this server>` |

> **Version reporting:** the version above is the `package.json` value carried in the
> MCP `serverInfo`. This server's `GET /health` currently returns
> `status`/`server`/`env`/`auth`/`retention`/`time` and does **not** yet expose the
> standardized `version`/`commit`/`builtAt` fields from
> [VERSIONING.md](../../docs/VERSIONING.md) — until `/health` is updated, read the
> build version from the MCP `initialize` `serverInfo.version` (or `package.json`).

### 2.1 Live vs pending — read this before you point anything at production

The production endpoint `https://xbrlmcp001.besca.app/mcp` is **not confirmed live
yet.** In [`wrangler.toml`](./wrangler.toml) the custom-domain route is **commented
out**:

```toml
# [[routes]]
# pattern   = "xbrlmcp001.besca.app/*"
# zone_name = "besca.app"
```

and the root monorepo README lists this server's status as **"Built (pending
deploy)."** The custom domain is registered as a Workers Custom Domain via the
Cloudflare API (`PUT /accounts/{account_id}/workers/domains`) **after** `XBRL_API_KEY`
is set (so there is never an open public window), then the route above is uncommented
and the worker redeployed. Until that final deploy lands:

- Calls to `https://xbrlmcp001.besca.app/*` may return a Cloudflare **404 / 1016**
  (route not provisioned) rather than a server response.
- **Use the staging worker** (`acra-xbrl-mcp-server-staging`, deployed via
  `npm run worker:staging`) for all testing. It has no `workers_dev = false`, so it
  is reachable at its `*.philip888.workers.dev` host.
- The worker's MCP identity is `acra-xbrl-mcp-server` v1.0.0 (production worker name
  `acra-xbrl-mcp-server-prod`, staging `acra-xbrl-mcp-server-staging`).

Confirm production is live with `GET /health` before switching an integration off
staging (see §3.6).

---

## 3. Setup — pick your integration path

### 3.1 Get / rotate an API key

`/mcp` and `/package` are Bearer-gated whenever the `XBRL_API_KEY` secret is set
(always, in production). Store the key in your credential vault. To issue or rotate
keys (comma-separate multiple for rotation / per-client — any listed key is
accepted, remove one to revoke it):

```bash
cd servers/acra-xbrl
npx wrangler secret put XBRL_API_KEY --env production
# paste: key1,key2
# (or: npm run secret:set   — targets the default/production env)
```

`GET /health` reports `"auth":"bearer"` once a key is set (`"open"` in dev when no
key is configured). No redeploy is needed after changing the secret.

### 3.2 As a Claude plugin (fastest for a Claude/DE session)

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install acra-xbrl
```

Registers the hosted MCP endpoint (`https://xbrlmcp001.besca.app/mcp`) and loads the
`acra-xbrl-filing` skill, which encodes the full FS → XBRL workflow (extraction,
mapping rules, enum gotchas, pre-flight loop, package download). Provide the Bearer
key via the plugin's MCP `headers` config. (Plugin install name: **`acra-xbrl`**.)

### 3.3 As a raw MCP endpoint (any MCP client)

```json
{
  "mcpServers": {
    "acra-xbrl": {
      "type": "http",
      "url": "https://xbrlmcp001.besca.app/mcp",
      "headers": { "Authorization": "Bearer <XBRL_API_KEY>" }
    }
  }
}
```

While production is pending (§2.1), point `url` at the staging host instead.

### 3.4 Downloading the zip via `POST /package`

The `/package` endpoint runs the same generation pipeline as
`xbrl_package_download` but returns **raw zip bytes** (not base64) with a
`Content-Disposition` filename — ideal for a "Download XBRL" button or a script.
Body is `{ template?, entity, facts }`. It requires the same Bearer auth.

```js
const res = await fetch('https://xbrlmcp001.besca.app/package', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': `Bearer ${key}`,
  },
  body: JSON.stringify({ template: 'sg-sim', entity, facts }),
});
const blob = await res.blob();                       // application/zip
const filename = res.headers.get('Content-Disposition')
  ?.match(/filename="(.+)"/)?.[1] ?? 'xbrl-filing.zip';
// X-Validation-Summary header carries the pre-flight summary string
// trigger browser download of blob as filename
```

From the shell, save the bytes directly:

```bash
curl -s -X POST https://xbrlmcp001.besca.app/package \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $XBRL_API_KEY" \
  --data @filing.json \
  -D headers.txt -o xbrl-filing.zip
# response is application/zip with Cache-Control: no-store — nothing is stored server-side
```

### 3.5 In BeX Mind (OpCode tool step)

Register an L1 MCP connection (bex-server CRUD or the AI-Lab "MCP Builder" tab):

```jsonc
{
  "connection_name": "ACRA XBRL Filing",
  "server_url": "https://xbrlmcp001.besca.app/mcp",
  "transport":  "streamable_http",
  "timeout_ms": 30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" }
}
```

The key value goes in **BeX Vault** under `mcp.<connection_id>.bearer_token` (not in
L1). Reference a tool in an OpCode step:

```json
{
  "id": "preflight", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "acra-xbrl", "tool_name": "xbrl_filing_check" },
  "inputs": { "entity": "@collect.output.entity", "facts": "@map.output.facts" }
}
```

Read outputs downstream via OEL: `@preflight.output.ok`, `@preflight.output.errors`.

### 3.6 In BeX Ops (source connector)

```
POST /api/v1/bexo/config/source/connect  { "source_type": "mcp", "url": "https://xbrlmcp001.besca.app/mcp" }
```

BeX runs `tools/list` and auto-drafts one Capability per tool.

### 3.7 Verify setup

```bash
# Liveness / identity (open, no auth):
curl -s https://xbrlmcp001.besca.app/health
# → {"status":"ok","server":"acra-xbrl-mcp","env":"production","auth":"bearer","retention":"none","time":"..."}

# A sample concept search over /mcp (Bearer required):
curl -s -X POST https://xbrlmcp001.besca.app/mcp \
  -H 'Content-Type: application/json' -H "Authorization: Bearer $XBRL_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"xbrl_concept_search","arguments":{"query":"Trade receivables"}}}'
# top hit → sg-as_TradeAndOtherReceivables

# Offline: exercise all 8 tools + negative checks against the built registry (no network):
cd servers/acra-xbrl
npm run build && npm run smoke     # writes .smoke/instance.xbrl for external validation
```

> While production is pending (§2.1), run the curl checks against the staging host.
> `npm run smoke` never touches the network — it dispatches through the compiled
> tool registry, so it works regardless of deploy status.

---

## 4. The agent workflow — how to drive it

The tools mirror the workflow in the filing skill
([skills/acra-xbrl-filing/SKILL.md](./skills/acra-xbrl-filing/SKILL.md)). The agent
reads the FS itself, then calls the tools in order, carrying facts forward (the
server keeps no state) and pausing at the **human checkpoint** before generation.

```
                    ┌─────────────────────────────────────────────────────┐
 FS document        │  AGENT (judgement): read the FS (PDF/XLSX/DOCX),     │
 (PDF/XLSX/DOCX) ──▶│  extract line items (label + current + prior),      │
                    │  and map each to a taxonomy concept id (§5)          │
                    └─────────────────────────────────────────────────────┘
                                        │  labels + values
                                        ▼
  0. Requirements    xbrl_requirements_get · xbrl_template_list
  1. Map to concepts xbrl_mapping_suggest · xbrl_concept_search · xbrl_statement_get
                     (taxonomy ground truth — score ≥ 0.7 is a confident match)
                                                          ── SHOW MAPPING TABLE ─┐
  2. Build facts     one { concept, value, period } per line item              │ human
  3. Pre-flight      xbrl_filing_check  → fix every ERROR, resolve warnings     │ reviewer
                                                          ── CHECKPOINT ─────────┤
  4. Generate        xbrl_instance_generate  (XML + check report)               │
  5. Package         xbrl_package_download  /  POST /package                    │
                       └─ zip: instance.xbrl + validation-report.json           │
                                + FILING-SUMMARY.md            ── UPLOAD @ BizFinx ┘
```

**Golden rules for the agent:**
1. **Never invent a concept id.** Concept ids (`sg-as_Assets`, …) come **only** from
   `xbrl_concept_search` / `xbrl_mapping_suggest` / `xbrl_statement_get`.
2. **Enums are exact and case-sensitive** — e.g. `SFRS for Small entities` (lowercase
   'e'), `Simplified XBRL`, `Company level`. On an `ENUM_VALUE` error, copy an allowed
   option verbatim from the error message (or list them with
   `xbrl_statement_get {statement:"FilingInformation"}`).
3. **Values are unscaled units** (`1850000`, not `1850` with thousands rounding).
   Expenses are **positive** — the calculation linkbase weights handle subtraction;
   use `sign_negate: true` only for genuinely negative balances (e.g. accumulated
   losses).
4. **Show the reviewer the mapping table** (label → concept → value) before
   generating. Never silently drop an FS line item — report unmapped lines.
5. **Fix every `error` from `xbrl_filing_check` before generating.** The BizFinx
   portal re-validates at upload; a clean pre-flight catches most rejections but is
   not the authoritative check.

---

## 5. The data contract the agent must produce

Two objects: `entity` (filing information) and `facts[]` (the tagged line items).
Full field tables are in [DOCUMENTATION.md](./DOCUMENTATION.md#data-model); the
essentials:

### 5.1 `entity` (filing information)

```jsonc
{
  "uen": "201912345A",                     // required — Singapore UEN
  "name": "SUNRISE TRADING PTE. LTD.",     // required — as registered in BizFile
  "current_period_start": "2025-01-01",    // required (yyyy-mm-dd)
  "current_period_end":   "2025-12-31",    // required
  "prior_period_start":   "2024-01-01",    // needed for any period:"prior" fact
  "prior_period_end":     "2024-12-31",
  "nature": "Company level",               // 'Company level' (default) | 'Consolidated'
  "presentation_currency": "SGD",          // ISO 4217, default SGD
  "rounding_level": "Actual",              // 'Actual' | 'Thousands' | 'Millions' → sets decimals
  "accounting_standard": "SFRS for Small entities",  // exact enum string
  "type_of_xbrl_filing": "Simplified XBRL",
  "going_concern": "Yes",                  // 'Yes' | 'No'
  "audited": "No",
  "extra_dei": {}                          // map of additional sg-dei concept id → value
}
```

The server auto-emits the `sg-dei` filing-information facts from `entity` (including
`TaxonomyVersion = Simplified_XBRL_2026_v1.0` and the software-name tag). Do **not**
set `TaxonomyVersion` by hand.

### 5.2 `facts[]` (one entry per concept / period)

```jsonc
{
  "concept": "sg-as_Assets",   // required — catalog id, from the search tools ONLY
  "value": 1850000,            // required — number for monetary/numeric; exact enum string for enumerated
  "period": "current",         // 'current' (default) | 'prior'
  "restated": false,           // true on a prior fact → tags RestatedMember
  "sign_negate": false,        // negate the value (e.g. accumulated losses given as positive)
  "dimensions": [],            // [axisQName, memberQName][] — overrides automatic dimensions (rare)
  "decimals": null             // per-fact override of the rounding-derived decimals
}
```

Dimensions are automatic (`nature` drives the Consolidated/Separate axis); only pass
`dimensions` for member-specific note breakdowns.

### 5.3 Finding concept ids (the mapping step)

- **Batch:** `xbrl_mapping_suggest { labels: [...] }` → `{ mappings: [{label, best,
  alternatives}] }`. Accept `best` when its `score` ≥ 0.7 after a label sanity-check.
- **Single / low-score:** `xbrl_concept_search { query, statement? }` — optionally
  restrict to a statement (`SFPCurrentNonCurrent`, `ISNature`, `NoteRevenue`,
  `NoteTradeAndOtherReceivables`, `NoteTradeAndOtherPayables`).
- **Whole statement:** `xbrl_statement_get { statement }` lists the ordered concepts
  (with abstract headers, datatypes, period types, enumerations).
- The income statement is **by nature** — there is no Cost of Sales concept in
  Simplified XBRL. Map expense lines to nature concepts
  (`sg-as_EmployeeBenefitsExpense`, `sg-as_DepreciationExpense`, …) and leave an
  unmappable subtotal untagged rather than forcing a wrong concept.

---

## 6. Reading tool results

Over `/mcp`, every tool returns its result as a JSON object in **two** places: the
canonical `text` content block (the JSON serialized as a string — `JSON.parse` it),
**and** a `structuredContent` object with the same payload (emitted additively for
every object result, so BeX/OEL and Pilotage clients can read typed fields directly).
Older clients that only read `content[]` are unaffected. On failure the response has
`isError: true` and `text: "Error: <message>"`.

Fields to watch:

- `xbrl_filing_check` → `{ ok, errors[], warnings[], summary }`. **`ok:false` means
  do not generate** — resolve every `errors[].code` first (see §7). Surface
  `warnings[]` (e.g. `DISCLOSURE_MISSING`) to the reviewer.
- `xbrl_instance_generate` → `{ xml, checks, stats:{contexts,units,facts}, skipped[] }`.
  A non-empty `skipped[]` means a fact was dropped (unknown/abstract concept) — treat
  it as a mapping bug.
- `xbrl_package_download` → `{ filename, mime, size, zip_base64, checks, note }`.
  **Decode `zip_base64` (base64 → bytes) and save as `filename`.**
- `POST /package` → the zip bytes directly, with the pre-flight summary in the
  `X-Validation-Summary` response header.

The zip always contains `instance.xbrl` (upload this to BizFinx),
`validation-report.json`, and `FILING-SUMMARY.md`. Nothing is retained server-side —
if the user loses the zip, regenerate it from the same `{entity, facts}`.

## 7. Error handling for the agent

`xbrl_filing_check` (and the check report inside `generate` / `package`) returns
structured `errors[]` / `warnings[]`. Errors block generation; warnings do not.

| Situation | What you get | Agent should |
|---|---|---|
| Core mandatory element not tagged | `errors[]` `MANDATORY_MISSING` | collect the missing item (ask the user if not in the FS) and add the fact |
| Value not an allowed enum option | `errors[]` `ENUM_VALUE` (exact, case-sensitive) | copy an allowed option verbatim from the message |
| Fully-tagged rollup disagrees with taxonomy calc | `errors[]` `CALC_MISMATCH` | re-check extraction; the components must tie to the total |
| Assets ≠ Liabilities + Equity | `errors[]` `BALANCE_EQUATION` | re-check the SFP extraction |
| Bad / abstract concept id | `errors[]` `UNKNOWN_CONCEPT` / `ABSTRACT_CONCEPT` | re-map via the search tools; never hand-build ids |
| Input sanity | `NON_NUMERIC` / `NO_PRIOR_PERIOD` / `DATE_FORMAT` / `PERIOD_ORDER` / `ENTITY_NAME` | fix the offending entity/fact field |
| Expected disclosure absent | `warnings[]` `DISCLOSURE_MISSING`, `CALC_PARTIAL`, `DUPLICATE_FACT`, `UEN_FORMAT`, `PERIOD_OVERLAP` | resolve what you can; tell the user the rest (non-blocking) |
| Missing/wrong Bearer key | HTTP `401 {"error":"Unauthorized"}` | fix the `Authorization: Bearer` credential |
| Missing required tool argument | JSON-RPC `-32602` | supply the argument and retry |
| Production custom domain not yet live | Cloudflare `404` / `1016` on `xbrlmcp001.besca.app` | point at the staging host until the final deploy lands (§2.1) |

## 8. Human checkpoint (do not skip)

The reviewer must approve the **mapping table** (label → concept → value) before you
call `xbrl_instance_generate` or `xbrl_package_download`. The server flags problems;
the human decides. Tell the user plainly: this package passes the server's pre-flight
checks (which catch most rejections), but **ACRA's BizFinx portal performs the final,
authoritative validation at upload.**

## 9. Pairing with an FS source (typical production flow)

`acra-xbrl` never calls other servers and never reads the FS itself. The agent
orchestrates:

1. **Source** — the user's FS document (PDF/XLSX/DOCX), or a system that produced it.
2. **Agent** — read the FS, extract each line item (label + current + prior), map to
   concepts via the search tools, attach the mapping to the audit trail.
3. **acra-xbrl** — `xbrl_filing_check` → fix errors → `xbrl_package_download` /
   `POST /package`.
4. **Human** — review the mapping table, then upload `instance.xbrl` to BizFinx.

## 10. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `404` / Cloudflare `1016` on `xbrlmcp001.besca.app` | Production custom domain not provisioned yet — use the staging host (§2.1). |
| `401` on every `/mcp` or `/package` call | Missing/incorrect `Authorization: Bearer` header, or the key was rotated out of `XBRL_API_KEY`. |
| `xbrl_filing_check` `ok:false` you can't clear | Read `errors[].code` against §7; `CALC_MISMATCH` / `BALANCE_EQUATION` almost always mean an extraction/typo error, not a concept problem. |
| `ENUM_VALUE` on an entity field | Enum strings are case-sensitive; copy the allowed option exactly (e.g. `SFRS for Small entities`, not `SFRS for Small Entities`). |
| `xbrl_instance_generate` returns a non-empty `skipped[]` | A fact used an unknown/abstract concept id — re-map it via the search tools. |
| A `period:"prior"` fact errors with `NO_PRIOR_PERIOD` | Supply `prior_period_start` / `prior_period_end` in `entity`. |
| Tool result looks like an opaque string, not an object | The `text` content block is JSON — `JSON.parse` it. Newer clients can instead read the `structuredContent` object (same payload) directly. |
| Client shows tool arguments as one blob | Older MCP client cached an old `tools/list` — re-run discovery. |
| `/package` download is empty / errors 422 | Body must be `{ template?, entity, facts[] }`; a generation error returns HTTP 422 with `{error}`. |

## 11. Extending the taxonomy / templates (pointer)

- Only `sg-sim` (Simplified XBRL) is embedded today. Full XBRL (`sg-sfrs`) and the
  FSH templates need their catalogs generated + embedded via the same pipeline.
- The concept catalog (`src/data/catalog-sg-sim.ts`) is **auto-generated** — do not
  hand-edit. It is produced from the official ACRA Taxonomy 2026 by `build_catalog.py`
  in the companion `acra-xbrl-mcp` repo, then embedded via
  `scripts/embed-catalog.mjs`. See [CLAUDE.md](./CLAUDE.md) for the full recipe.

Deploy cycle for any change:
```bash
cd servers/acra-xbrl
node scripts/embed-catalog.mjs   # only after a taxonomy/catalog update
npm run build
npm run smoke                     # exercises all 8 tools incl. negative checks
npm run worker:staging            # verify on staging first
npm run worker:deploy             # production (uncomment the custom_domain route on the final deploy)
```

---

## Appendix — Tool quick reference

The **8 core filing tools** are prefixed `xbrl_` and are pure functions of their
inputs (no state). Grouped by workflow stage, as they appear in the registry
(`src/tools/registry.ts` → `toolDefs`).

| Stage | Tool | Purpose |
|---|---|---|
| 0 | `xbrl_template_list` | List supported filing templates + taxonomy version (currently `sg-sim`) |
| 0 | `xbrl_requirements_get` | Statement structure + mandatory filing-information fields for a template |
| 1 | `xbrl_concept_search` | Fuzzy-search taxonomy concepts by label (the mapping ground truth) |
| 1 | `xbrl_statement_get` | Ordered concepts of one statement/note (headers, datatypes, enums) |
| 1 | `xbrl_mapping_suggest` | Batch label → concept suggestions with confidence scores |
| 3 | `xbrl_filing_check` | Pre-flight validation: mandatory / enums / calc arcs / balance / date-UEN sanity |
| 4 | `xbrl_instance_generate` | Generate the XBRL 2.1 instance XML + check report |
| 5 | `xbrl_package_download` | Filing package zip (base64); same payload to `POST /package` returns raw zip bytes |

### Additive: Pilotage extension tools

The registry also exposes the **Pilotage** extension (`io.github.jafarsa0/pilotage`,
wire 1.1) additively — the 8 `xbrl_*` tools are unchanged. These 5 `pilotage_*` tools
present the same taxonomy/validation/generation engine as a program-valued
`manifest · guides · catalog · validate · execute` loop for the language
`acra-sim-xbrl/2026` (`src/tools/registry.ts` → `pilotageToolDefs`).

| Tool | Purpose |
|---|---|
| `pilotage_manifest` | Server manifest — wire version + the languages/competence layers offered. Read first. |
| `pilotage_get_guide` | Guide index for `acra-sim-xbrl/2026` (no `id`), or one guide body (`language` + `id`) |
| `pilotage_catalog` | Look up the versioned taxonomy vocabulary; returns a `catalog_version` token to pin |
| `pilotage_validate_filing` | Side-effect-free pre-flight of a filing program → `{ valid, diagnostics[], catalog_version, plan }` |
| `pilotage_run_filing` | Generate the instance from a validated program; refuses with `catalog_drift` if the pinned taxonomy moved |
