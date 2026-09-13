# sgtaxcomp — User & Integration Guide

How to set up the Singapore Corporate Tax Computation MCP server and drive it from
an agent workflow (a Tax Computation Digital Employee, a Claude session, or a BeX
OpCode). For the tool-by-tool reference see [DOCUMENTATION.md](./DOCUMENTATION.md);
for BeX protocol conformance see [BEX-COMPLIANCE.md](./BEX-COMPLIANCE.md); for dev
and maintenance notes see [CLAUDE.md](./CLAUDE.md).

> **This is a thin, stateless engine over the SG CIT Rule Book — preparation
> support, not tax advice.** It stores no case data and calls no upstream API. The
> agent supplies the classified case facts and carries all state between calls; the
> server does deterministic computation, the agent does interpretation and
> classification, and a **human approves before any client release or IRAS filing.**

---

## 1. What this server is (and is not)

| It **does** (deterministic) | It **does not** do (agent + human) |
|---|---|
| Validate case structure, basis period, filing form | Read/OCR documents, extract figures |
| Foot schedules (add-backs, non-taxable, CA, FA reconciliation) | Classify accounts into tax categories |
| Apply YA rates, exemptions (PTE/SUTE), CIT rebate | Decide capital-vs-revenue, elections, judgement calls |
| Re-foot the full computation + run QC | Approve or file the computation |

The division is the whole design: **AI judgement in, deterministic math out, human
approval at the gate.**

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://sgtaxcompmcp001.besca.app/mcp` |
| **Service** | `sgtaxcomp-mcp-server` (Cloudflare Worker; prod name `sgtaxcomp-mcp-server-prod`) |
| **Transport** | MCP over Streamable HTTP (JSON-RPC 2.0) — `POST /mcp` (single + batch), `GET /mcp` (SSE keep-alive), `DELETE /mcp` (teardown) |
| **Inbound auth** | `Authorization: Bearer <SGTAX_API_KEY>` (or `x-api-key`) — gates *who may call this MCP server*. Open in dev, required in prod |
| **Upstream creds** | none — the server calls no upstream API; the agent supplies all case facts |
| **Health** | `GET https://sgtaxcompmcp001.besca.app/health` (open, no auth) |
| **Tools** | 20 (`sgtax_*`) — phase-1 deterministic core, grouped by stage (see Appendix) |
| **State** | none — stateless, zero retention; the agent carries case state |
| **Version** | `0.1.0` (from `package.json` / MCP `serverInfo.version`). `/health` also reports `rulebook_version` + `parameters_version` — see [VERSIONING.md](../../docs/VERSIONING.md) |
| **Rulebook** | `sg_cit_rule_book_v0.2` — rates, exemptions and caps are **data**, never assumed |
| **Staging** | `https://sgtaxcomp-mcp-server-staging.philip888.workers.dev/mcp` (open, for testing) <confirm: account subdomain `philip888` in the staging URL> |

> **Version note:** per [VERSIONING.md](../../docs/VERSIONING.md), `/health` should
> also emit `version` / `protocolVersion` / `commit` / `builtAt`. The deployed
> `/health` currently emits `rulebook_version` + `parameters_version` only, and the
> MCP `serverInfo.version` is `0.1.0`. <confirm: wire `gen-version` stamping into
> `/health` so the deployed build version is reported.>

## 3. Human checkpoints — preparation support, not tax advice

This is the single most important thing to get right: **every computation is
preparation support and requires professional human review before client release or
IRAS filing.** The server *flags* judgement items; the human *decides*.

The skill defines mandatory human review for: capital-vs-revenue, wholly-and-
exclusively, foreign income, motor vehicles, medical cap, donations, S14N, asset
qualification, CA claim/defer, group relief, loss carry-back, EIS, and foreign tax
credit. Use the checkpoint object (see the skill) with decisions
`approve | amend | reject | request_clarification | mark_not_applicable`. Final
reviewer approval is required before any release or filing.

- The server **never** silently makes a capital-vs-revenue, exemption, or election
  call — it surfaces a `review_flag` instead.
- `sgtax_payload_generate` **refuses** (`status:"blocked"`) until `sgtax_qc_run`
  passes and every flag is resolved. The gate cannot be bypassed.

## 4. Setup — pick your integration path

### 4.1 Set / rotate the inbound API key

Production `/mcp` is Bearer-gated by `SGTAX_API_KEY`, a secret on the Cloudflare
Worker; store it in your credential vault. To issue or rotate keys (comma-separate
multiple for rotation / per-client):

```bash
cd servers/sgtaxcomp
npx wrangler secret put SGTAX_API_KEY --env production
# paste: key1,key2   (any listed key is accepted; remove one to revoke it)
```

`GET /health` reports `"auth":"bearer"` once a key is set, `"open"` when it isn't.
No redeploy is needed after changing the secret. The server has **no upstream
credentials** to configure — it calls no external API.

### 4.2 As a Claude plugin (fastest for a Claude/DE session)

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install sgtaxcomp
```

This registers the hosted endpoint and loads the SG CIT skill and commands. The
bundled `.claude-plugin/plugin.json` points its `mcpServers` block at
`https://sgtaxcompmcp001.besca.app/mcp` **without** an auth header, so for the
Bearer-gated production endpoint supply the key via your MCP client's server
`headers` config (`Authorization: Bearer <SGTAX_API_KEY>`), or use the URL-key
route in §4.4.

### 4.3 As a raw MCP endpoint (any MCP client)

```json
{
  "mcpServers": {
    "sgtaxcomp": {
      "type": "http",
      "url": "https://sgtaxcompmcp001.besca.app/mcp",
      "headers": { "Authorization": "Bearer <SGTAX_API_KEY>" }
    }
  }
}
```

The `Authorization` header carries the inbound key. There are no upstream
credentials — the agent supplies all case facts in each tool call's arguments.

### 4.4 In Claude.ai / Cowork (custom connector)

The Cowork **custom connector** dialog only accepts a URL plus optional OAuth
client credentials — there is **no field for a Bearer token or custom header**.
Note also that a plugin's bundled `mcpServers` block is a *Claude Code* feature;
Cowork ignores it (you get the plugin's skills and commands, but no tools).

For Cowork, use the URL-key route with a **dedicated per-client key**:

```
Customize -> Connectors -> + -> Add custom connector
URL: https://sgtaxcompmcp001.besca.app/mcp/k/<CLIENT_KEY>
(leave the OAuth fields empty)
```

> **Security:** the key is in the URL, so it can appear in request logs. Issue a
> separate, independently-revocable key for each connector, never the shared/BeX
> key, and prefer `/mcp` + `Authorization: Bearer` for any client that supports
> headers.

### 4.5 In BeX Mind (OpCode tool step)

Register an L1 MCP connection (bex-server CRUD or the AI-Lab "MCP Builder" tab):

```jsonc
{
  "connection_name": "SG Tax Computation",
  "server_url": "https://sgtaxcompmcp001.besca.app/mcp",
  "transport":  "streamable_http",
  "timeout_ms": 30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" }
}
```

The key value goes in **BeX Vault** under `mcp.<connection_id>.bearer_token` (not in
plaintext L1). Reference a tool in an OpCode step:

```jsonc
{
  "id": "assemble_tc", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "sg-tax", "tool_name": "sgtax_computation_assemble" },
  "inputs": {
    "ya": "@input.ya",
    "net_profit_or_loss_before_tax": "@classify.output.npbt",
    "less_non_taxable_income": "@nontaxable.output.total",
    "add_non_deductible_expenses": "@addbacks.output.total",
    "less_current_year_capital_allowances": "@ca.output.total_capital_allowances"
  }
}
```

Read outputs downstream via OEL, e.g.
`@assemble_tc.output.final_computation_object.net_tax_payable`.

### 4.6 In BeX Ops (source connector)

```
POST /api/v1/bexo/config/source/connect  { "source_type": "mcp", "url": "https://sgtaxcompmcp001.besca.app/mcp" }
```

BeX runs `tools/list` and auto-drafts one Capability per tool. Supply the inbound
Bearer key in the connection's auth config so drafted Capabilities can call `/mcp`.

### 4.7 Verify setup

```bash
# 1. Health (open, no auth) — confirms the server is up and whether inbound auth is on
curl -s https://sgtaxcompmcp001.besca.app/health
# → {"status":"ok","server":"sgtaxcomp-mcp","env":"production","auth":"bearer",
#    "url_key_route":"/mcp/k/{key}","retention":"none","rulebook_version":"0.2",
#    "parameters_version":"...","available_yas":[2026],"time":"..."}

# 2. Full end-to-end smoke test — drives all tools against a worked case
cd servers/sgtaxcomp
SGTAX_URL=https://sgtaxcompmcp001.besca.app SGTAX_KEY=<key> node scripts/demo-case.mjs
```

If `/health` shows `"auth":"open"` you are hitting a dev/staging build with no key
set; a wrong or missing Bearer key on prod `/mcp` returns HTTP `401` before the call
reaches any tool.

## 5. The agent workflow — how to drive it

The tools mirror the six-stage workflow in the SG CIT skill
([skills/sgtaxcomp/SKILL.md](./skills/sgtaxcomp/SKILL.md)). The agent calls them in
order, carrying results forward (the server keeps no state), and pausing at the
**human checkpoints** (§3).

```
                    ┌─────────────────────────────────────────────────────┐
 Source docs / Xero │  AGENT (judgement): read, extract, classify facts    │
 ledger  ──────────▶│  into the controlled taxonomy (§6)                   │
                    └─────────────────────────────────────────────────────┘
                                        │  classified facts
                                        ▼
  0. Version check   sgtax_rulebook_info · sgtax_parameters_get
  1. Case opening    sgtax_case_validate · _validate_period · _determine_form
                     · _documents_check · sgtax_dpl_validate        ── CHECKPOINT ─┐
  2. Classify/foot   sgtax_income_execute · _expense_execute                       │
                     sgtax_nontaxable_compute · _addbacks_compute    ── CHECKPOINT ─┤ human
  3. Assets & CA     sgtax_fixed_assets_reconcile · _capital_allowances_compute    │ reviewer
  4. Assemble        sgtax_computation_assemble  (foots waterfall, PTE/SUTE, rebate)│
  5. QC & payload    sgtax_qc_run → sgtax_payload_generate  (blocked until QC pass) │
                                                             ── FINAL APPROVAL ─────┘
```

**Two ways to assemble:**
- **Step-by-step** (transparent): call each schedule/exemption tool, show the
  reviewer, then feed the totals into `sgtax_computation_assemble`.
- **One-shot**: give `sgtax_computation_assemble` the component totals directly — it
  computes chargeable income, picks the exemption regime, applies tax + rebate, and
  returns the full `final_computation_object`. (This is what `demo-case.mjs` does.)

**Golden rules for the agent:**
1. Always `sgtax_rulebook_info` / `sgtax_parameters_get` **first** — confirm the YA
   is supported and note the versions.
2. Never invent a `tax_category` outside §6 — use `human_review_required` and raise
   a clarification.
3. Never override a server number or hard-code a rate.
4. Route every `review_flag` the tools return to a human before finalising.
5. `sgtax_payload_generate` **will refuse** until `sgtax_qc_run` passes — don't try
   to bypass it.

## 6. The data contract the agent must produce

### 6.1 Line item (fed to income/expense/schedule tools)

```jsonc
{
  "description": "Depreciation of fixed assets",
  "amount": 55000,
  "tax_category": "depreciation_addback",   // MUST be a code from §6.2
  "source_ref": "GL:6100",                  // document/sheet/row for the audit trail
  "confidence": 0.98,                        // optional AI confidence
  "review_flags": []                         // optional agent-attached triggers
}
```

### 6.2 Controlled taxonomy (`tax_category` codes)

**Do not hand-maintain this list — read it from the source of truth:**

- **At runtime:** `sgtax_rulebook_info` → `tax_categories` (the live list).
- **In the schema:** `tax_category` is published as a JSON-Schema **`enum`** on every
  line-item input, so any MCP client (and the BeX builder) shows you the valid
  values directly. See [`schemas/sgtaxcomp-tools.schema.json`](./schemas/sgtaxcomp-tools.schema.json).

Both are generated from the rulebook taxonomy, so they can never drift from the
rules the engine actually enforces. Codes group roughly as: income
(`taxable_trade_income`, `exempt_income`, …), expense/add-backs
(`depreciation_addback`, `motor_vehicle_addback`, …), allowances/reliefs
(`capital_allowance_item`, `approved_donation`, …), and carry-forward
(`unutilised_loss`, …).

Fallback: **`human_review_required`** — use this for anything that doesn't clearly
fit and raise a clarification. **Never invent a code**; an unrecognised code is
rejected with an `invalid_category` review flag.

### 6.3 Case object

```jsonc
{
  "case_id": "TAX-2026-ACME",
  "company_name": "Acme Pte Ltd",
  "uen_or_tax_ref": "201912345A",
  "fye": "2025-12-31",
  "ya": 2026,
  "basis_period": { "start": "2025-01-01", "end": "2025-12-31" },
  "company_type": "ordinary_company",
  "revenue": 3200000,
  "first_three_yas": false,
  "claims": { "group_relief": false, "foreign_tax_credit": false }
}
```

## 7. Reading tool results

Every result is a JSON object returned in **`structuredContent`** (and a text copy).
Common fields to watch:

- `review_required` / `review_flags[]` — **surface these to the reviewer**; a
  populated `review_flags` means a judgement item or an invalid category.
- `notes[]` — human-readable explanation of what the tool did.
- `total`, `final_computation_object`, `net_tax_payable` — the numbers.
- In BeX/OEL, address fields directly, e.g.
  `@assemble.output.final_computation_object.chargeable_income_after_exemption`.

Every tool publishes an **`outputSchema`** describing exactly what it returns, so
you can bind downstream fields without guessing — see §12. If your client shows
`structuredContent` empty, read the `text` content — it's the same JSON.

## 8. Error handling for the agent

| Situation | What you get | Agent should |
|---|---|---|
| Wrong / missing inbound Bearer key | HTTP `401`, JSON-RPC error `-32001` "Unauthorized" | fix the `Authorization: Bearer` header (this is `SGTAX_API_KEY`) |
| Tool ran, business condition failed (e.g. unsupported YA) | result with `isError:true` and a message | read the message, fix inputs or escalate |
| Missing required argument | JSON-RPC `-32602` | supply the argument and retry |
| Unknown tool name | `Unknown tool: <name>` / JSON-RPC `-32601` | correct the tool name |
| QC not passed | `sgtax_payload_generate` → `status:"blocked"` | resolve blocking QC items, re-run `sgtax_qc_run` |

## 9. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `/health` `available_yas` doesn't list your YA | That YA's parameters aren't in the rulebook — add them (see §11). Calling it returns `isError` by design (rates are never assumed). |
| `401` on every call | Missing/incorrect `Authorization: Bearer` header, or the key was rotated out. This is `SGTAX_API_KEY`. |
| "It worked in dev, 401 in prod" | Dev/staging can run **open** (no `SGTAX_API_KEY` set); prod requires it. Set the Bearer header for prod. |
| `structuredContent` empty in your client | Older MCP client — read the `text` content (it's the same JSON). |
| Client shows arguments as one opaque blob | It cached an older tool list — re-run discovery (in BeX: **Discover** on the connection). |
| Numbers don't foot after a data change | The rulebook edit wasn't rebuilt — `npm run build` regenerates the embedded copy before deploy. |
| Tool result all `review_required:true` | Expected until the reviewer supplies QC evidence and resolves flags — that's the gate working. |

## 10. Pairing with Xero (typical production flow)

`sgtaxcomp` never calls other servers. The agent orchestrates:

1. **Xero MCP** (`xero-stateful`, e.g. `xeromcp002.besca.app`) — pull the trial balance / P&L / GL for the basis period.
2. **Agent** — extract figures, classify each into the §6.2 taxonomy, attach `source_ref`.
3. **sgtaxcomp** — feed the classified facts through the §5 pipeline.
4. **Human** — review flagged items, approve the final payload.

## 11. Updating tax rules (pointer)

- **Rates / thresholds / new YA / taxonomy** → edit `src/data/rulebook.json`, bump
  `parameters_version` + `metadata.version`, `npm run build`, deploy. **No code change.**
- **New computation / new tool** → add a pure function in `src/engine/*`, wire it in
  `src/tools/registry.ts`, deploy.
- Full recipe: [CLAUDE.md](./CLAUDE.md) ("Updating the rulebook" / "Adding a phase-2 tool").

Deploy cycle for any change:
```bash
cd servers/sgtaxcomp
npm run build
npx wrangler deploy --env staging      # verify first
npx wrangler deploy --env production
```

## 12. The schema set (the contract)

Every tool publishes a fully-typed **`inputSchema`** and **`outputSchema`** over
`tools/list`, so you should rarely need to guess anything:

- Field **descriptions and examples** on every property — including where a value
  comes from (e.g. `less_current_year_capital_allowances` → *"From
  sgtax_capital_allowances_compute.total_capital_allowances"*).
- **Enums** where values are constrained — `tax_category` (the taxonomy codes),
  CA `method`, `exemption_regime`, `recommended_form`, QC `status`.
- The whole set in one readable file:
  **[`schemas/sgtaxcomp-tools.schema.json`](./schemas/sgtaxcomp-tools.schema.json)**.

That file is **generated from the live tool registry** (`npm run schemas`), so it
cannot drift from what the server actually publishes. Regenerate it after changing
any tool. To inspect the schemas straight from a running server instead:

```bash
curl -s -X POST https://sgtaxcompmcp001.besca.app/mcp \
  -H 'Content-Type: application/json' -H "Authorization: Bearer $SGTAX_API_KEY" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq '.result.tools[] | {name, inputSchema, outputSchema}'
```

Output schemas are intentionally permissive (only always-present fields are
`required`, extra properties allowed), so a validating client cannot fail on an
optional field.

---

## Appendix — Tool quick reference

20 tools, all prefixed `sgtax_`. Grouped by workflow stage as they appear in the
registry (`src/tools/registry.ts`). Each maps to a rulebook tool (verb-first name),
shown as `rulebook: <name>` in the tool description.

### Stage 0 — Versions & parameters (2)

| Tool | Purpose |
|---|---|
| `sgtax_rulebook_info` | Rulebook / parameters / taxonomy versions, available YAs, taxonomy codes |
| `sgtax_parameters_get` | Full YA parameter block (rates, PTE/SUTE tiers, caps, rebate) |

### Stage 1 — Case opening (5)

| Tool | Purpose |
|---|---|
| `sgtax_case_validate` | Required company/case fields present |
| `sgtax_case_determine_form` | Form C / C-S / C-S (Lite) routing |
| `sgtax_case_validate_period` | Basis period ↔ YA consistency |
| `sgtax_documents_check` | Required documents present |
| `sgtax_dpl_validate` | Derived P&L ties to TB / UFS within tolerance |

### Stage 2 — Classification & schedules (6)

| Tool | Purpose |
|---|---|
| `sgtax_income_execute` | Aggregate income classifications by category |
| `sgtax_expense_execute` | Aggregate expense classifications (deductible vs add-back) |
| `sgtax_nontaxable_compute` | Non-taxable / exempt income schedule (total to deduct) |
| `sgtax_addbacks_compute` | Non-deductible add-back schedule (total to add back) |
| `sgtax_fixed_assets_reconcile` | Foot FA movement (opening + additions − disposals − depn = closing) |
| `sgtax_capital_allowances_compute` | Per-asset CA (low-value / annual caps) |

### Stage 3 — Exemptions, tax, rebate (4)

| Tool | Purpose |
|---|---|
| `sgtax_pte_compute` | Partial tax exemption |
| `sgtax_sute_compute` | Start-up tax exemption (first 3 YAs; eligibility-gated) |
| `sgtax_tax_compute` | Gross tax at the YA rate, less set-offs |
| `sgtax_rebate_compute` | CIT rebate (capped) + cash grant |

### Stage 4 — Assembly, QC, payload (3)

| Tool | Purpose |
|---|---|
| `sgtax_computation_assemble` | Foot the full TC waterfall, pick regime, apply tax + rebate |
| `sgtax_qc_run` | Re-foot arithmetic + evaluate QC checks (blocking) |
| `sgtax_payload_generate` | Final payload for human approval (refuses while QC unpassed) |
