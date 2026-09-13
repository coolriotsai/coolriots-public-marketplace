---
name: acra-xbrl-filing
description: >
  Prepare an ACRA Singapore XBRL filing from a company's financial statements.
  Use when the user wants to generate, validate, or download an XBRL filing for
  ACRA/BizFinx, convert FS (PDF/Excel/Word) to XBRL, or asks about Simplified
  XBRL tagging. Triggers: "file XBRL", "ACRA filing", "BizFinx", "convert my
  financial statements to XBRL", "annual return FS filing".
---

# ACRA XBRL Filing

Turn a company's financial statements into a validated ACRA **Simplified XBRL**
filing package using the `acra-xbrl` MCP tools.

## Division of labour

- **You (the agent)** read the FS document directly (PDF/XLSX/DOCX — use your own
  file reading) and do the semantic mapping of line items to taxonomy concepts.
- **The MCP server** is ground truth + deterministic machinery: taxonomy search,
  pre-flight validation, instance generation, zip packaging. It retains nothing.

## Workflow

### 1. Read the FS and extract line items
Read the user's FS file yourself. Collect every line item from the statement of
financial position, income statement, and the notes for revenue, trade
receivables, trade payables — label + current-year + prior-year values.

Numbers in parentheses are negative. Note the rounding (actual/thousands) and
currency from the FS header.

### 2. Collect entity / filing information
Call `xbrl_requirements_get` once to see what is needed. Required from the user
or the FS cover page:
- `uen` (e.g. 201912345A), `name` (as registered in BizFile)
- `current_period_start`/`current_period_end` (+ prior period if comparatives)
- `nature`: `Company level` or `Consolidated`
- audited? going concern? accounting standard?

**Enum values must match EXACTLY** (case-sensitive). Common ones:
- accounting_standard: `SFRS` | `SFRS for Small entities` (lowercase 'e') | `SFRS(I) (including simultaneous compliance with IFRS)`
- type_of_xbrl_filing: `Simplified XBRL`
- nature: `Company level` | `Consolidated`
When unsure, `xbrl_statement_get {statement:"FilingInformation"}` lists every
field's allowed options.

### 3. Map line items to concepts
For each FS line item, call `xbrl_mapping_suggest` with all labels at once.
- Accept suggestions with score ≥ 0.7 after a sanity check of the label.
- For low scores or misses, use `xbrl_concept_search` with rephrased queries,
  optionally restricted to a statement (`SFPCurrentNonCurrent`, `ISNature`,
  `NoteRevenue`, `NoteTradeAndOtherReceivables`, `NoteTradeAndOtherPayables`).
- Concept ids look like `sg-as_Assets`. Totals map to total concepts
  (`Total assets` → `sg-as_Assets`, `Total equity` → `sg-as_Equity`).
- The income statement is **by nature** — there is no Cost of Sales concept in
  Simplified XBRL. Map expense lines to nature concepts (e.g.
  `sg-as_EmployeeBenefitsExpense`, `sg-as_DepreciationExpense`) and leave
  unmappable subtotals untagged rather than forcing a wrong concept.
- Show the user the mapping table (label → concept → value) before generating.

### 4. Build facts
One fact per concept/period: `{ concept, value, period: "current"|"prior" }`.
- Values: plain numbers, **not** scaled (the rounding_level handles display).
- Expenses: positive numbers (the taxonomy weights handle subtraction). Use
  `sign_negate: true` only for genuinely negative balances (e.g. accumulated losses).
- Restated comparatives: add `restated: true` on the prior-period fact.

### 5. Pre-flight check, then generate
1. `xbrl_filing_check {entity, facts}` — fix every **error**:
   - `MANDATORY_MISSING` → collect the missing item (ask the user if not in the FS)
   - `ENUM_VALUE` → use one of the listed allowed options verbatim
   - `CALC_MISMATCH` / `BALANCE_EQUATION` → re-check extraction; totals must tie
   - Warnings (`DISCLOSURE_MISSING` etc.) — resolve what you can, tell the user the rest.
2. `xbrl_package_download {entity, facts}` → returns `zip_base64` + `filename`.
   Decode and save the zip for the user. The zip contains `instance.xbrl`
   (upload this to BizFinx), `validation-report.json`, and `FILING-SUMMARY.md`.

For a frontend download button instead: POST the same `{entity, facts}` JSON to
`https://xbrlmcp001.besca.app/package` (Bearer token required) — the response is
the zip bytes with a `Content-Disposition` filename.

## Hard rules

- NEVER invent concept ids — only use ids returned by the tools.
- NEVER silently drop an FS line item; report unmapped lines to the user.
- The user must review the mapping table before you generate the filing.
- Tell the user: ACRA's BizFinx portal performs the final validation at upload;
  this package passes pre-flight checks, which catch most rejections.
- No filing data is retained by the server — if the user loses the zip,
  regenerate it from the same inputs.
