# excel-mapper — User & Integration Guide

How to set up the Excel Mapper MCP server and drive it from an agent workflow (a
Digital Employee, a Claude session, or a BeX OpCode). For the tool-by-tool
reference — every input/output field — see [DOCUMENTATION.md](./DOCUMENTATION.md);
for architecture and maintenance notes see [CLAUDE.md](./CLAUDE.md); for the map
schema and anomaly vocabulary see [LAYER1_CONTRACT.md](./LAYER1_CONTRACT.md).

> **This server is Layer 1: a task-agnostic Excel sensor + query engine.** You give
> it an `.xlsx`; it builds a structural map (sheets → blocks → columns) with
> header-confidence and anomaly flags, and lets you query the data without loading
> the whole sheet into context. It stores the ingested workbook per tenant. It does
> **not** interpret business meaning or decide whether a layout is "correct" — that
> judgement is Layer 2 (your OpCode / Digital Employee).

**Quick answers**

- **Do I need an API key?** Yes — production is Bearer-gated. Send
  `Authorization: Bearer <EXCELMAP_API_KEY>` on every call; the key also selects your
  tenant (each key = an isolated store). Add/rotate keys with
  `wrangler secret put EXCELMAP_API_KEY --env production` (comma-separate for multiple).
- **What do I send in?** Call `xlmap_workbook_ingest` with **either** `file_base64` (the
  `.xlsx` bytes, base64-encoded — parsed synchronously, good for small/moderate files)
  **or** `url` (a **publicly reachable** HTTPS link the server fetches itself — parsed as
  an async job; poll `xlmap_workbook_status` until `ready`). You get back a `workbook_id`
  that every other tool takes.

---

## 1. What this server is (and is not)

| It **does** | It **does not** do |
|---|---|
| Parse an `.xlsx` and detect sheets, data blocks, header rows, and column types | Decide what the data *means* or which sheet answers a business question |
| Emit **evidence**: header `confidence`, `signals`, and controlled **anomaly flags** | Emit **verdicts** ("this template is broken", "this change is acceptable") |
| Answer structured queries + read-only SQL over the data, excluding total rows | Reshape pivoted data or resolve messy layouts for you |
| Read the raw grid verbatim (the fidelity fallback) and search cells | Retain your upstream credentials (there are none — the file is the input) |
| **Diff** two workbooks (added/removed columns & rows, layout/format changes) | Judge whether a diff passes a tolerance policy |

The division is deliberate: **evidence + capability out (Layer 1); judgement in the
agent / OpCode (Layer 2).** Use `confidence` + `anomalies` to decide whether to
trust the interpreted view or `xlmap_grid_read` the raw cells.

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://xlmapmcp001.besca.app/mcp` (production, **Live**, Bearer-gated). Staging: `https://excel-mapper-mcp-server-staging.philip888.workers.dev/mcp` |
| **Service** | `excel-mapper-mcp-server` (Cloudflare Worker; staging `…-staging`, prod `…-prod`) |
| **Transport** | MCP over Streamable HTTP (JSON-RPC 2.0) |
| **Inbound auth** | `Authorization: Bearer <EXCELMAP_API_KEY>` — gates *who may call this server* **and** selects the tenant |
| **Upstream creds** | none — the workbook (base64 or a URL) is the input |
| **Health** | `GET …/health` (open, no auth) |
| **Tools** | 11 (`xlmap_*`) — ingest, status, map, profile, grid, query, sql, search, diff, list, delete |
| **State** | one SQLite Durable Object **per tenant**; ingested workbooks persist until `xlmap_workbook_delete` |
| **Version** | `0.1.0` — reported by `/health` as `version` (+ `commit`, `builtAt`); source of truth is `package.json`. See [VERSIONING.md](../../docs/VERSIONING.md) |

## 3. The map → decide → query loop — the one thing to get right

Do not treat this like "read the whole sheet". The whole point is to keep the sheet
*out* of context and pull only the answer:

1. **Ingest once.** `xlmap_workbook_ingest` returns a `workbook_id` and the queryable
   `views[]`. Everything else takes that `workbook_id`. A **base64** ingest is
   synchronous (`status:"ready"`); a **URL** ingest is an async background job
   (`status:"pending"`) — poll `xlmap_workbook_status` until `ready` before profiling.
2. **Read the evidence.** `xlmap_sheet_profile` gives each block's `header.confidence`,
   `signals`, per-column `dtype`, and `anomalies`.
3. **Decide.** High confidence + no blocking anomaly → trust the view and query it.
   Low confidence, `multi_block_sheet`, or `pivoted_wide` → `xlmap_grid_read` the
   region and decide the structure yourself.
4. **Query.** `xlmap_data_query` / `xlmap_data_sql` over the block's `view_name`.

> **The Bearer key IS the tenant.** Your ingested workbooks are isolated to the key
> you connect with. A different key is a different, empty namespace. Never expect to
> pass a tenant id in tool arguments — BeX registers one key per connection, and that
> key selects your private store.

## 4. Setup — pick your integration path

### 4.1 Set / rotate the inbound key

`/mcp` is Bearer-gated by `EXCELMAP_API_KEY` when set (unset = open, dev only).
Comma-separate multiple keys for rotation / per-tenant isolation — **each distinct
key is a distinct tenant store.**

```bash
cd servers/excel-mapper
npx wrangler secret put EXCELMAP_API_KEY --env staging     # or --env production
# paste: tenantA_key,tenantB_key   (any listed key is accepted; remove one to revoke)
```

`GET /health` reports `"auth":"bearer"` once a key is set; no redeploy needed.

### 4.2 As a Claude plugin

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install excel-mapper
```

Registers the hosted MCP endpoint and loads the overview skill. Supply the Bearer key
via the plugin's MCP `headers` config.

### 4.3 As a raw MCP endpoint (any MCP client)

```json
{
  "mcpServers": {
    "excel-mapper": {
      "type": "http",
      "url": "https://excel-mapper-mcp-server-staging.philip888.workers.dev/mcp",
      "headers": { "Authorization": "Bearer <EXCELMAP_API_KEY>" }
    }
  }
}
```

Omit `headers` only against a dev deployment with no `EXCELMAP_API_KEY` set.

### 4.4 In BeX Mind (OpCode tool step)

Register an L1 MCP connection (bex-server CRUD or the AI-Lab "MCP Builder" tab):

```jsonc
{
  "connection_name": "Excel Mapper",
  "server_url": "https://excel-mapper-mcp-server-staging.philip888.workers.dev/mcp",
  "transport":  "streamable_http",
  "timeout_ms": 30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" }
}
```

The key value goes in **BeX Vault** under `mcp.<connection_id>.bearer_token` (not in
L1). Reference a tool in an OpCode step:

```jsonc
{
  "id": "ingest", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "excel-mapper", "tool_name": "xlmap_workbook_ingest" },
  "inputs": { "url": "@input.file_url", "filename": "@input.filename" }
}
```

Read outputs downstream via OEL, e.g. `@ingest.output.workbook_id`,
`@ingest.output.views`, `@ingest.output.anomalies`.

### 4.5 In BeX Ops (source connector)

```
POST /api/v1/bexo/config/source/connect  { "source_type": "mcp", "url": "https://excel-mapper-mcp-server-staging.philip888.workers.dev/mcp" }
```

BeX runs `tools/list` and auto-drafts one Capability per tool. Supply the Bearer key
in the connection's auth config.

### 4.6 Verify setup

```bash
# 1. Health (open) — confirms the server is up and whether inbound auth is on
curl -s https://excel-mapper-mcp-server-staging.philip888.workers.dev/health
# → {"status":"ok","server":"excel-mapper-mcp","auth":"open","tool_count":10,...}

# 2. A real tool call — ingest a workbook from a URL, then read its map
curl -s -X POST https://excel-mapper-mcp-server-staging.philip888.workers.dev/mcp \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <EXCELMAP_API_KEY>' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"xlmap_workbook_ingest",
                 "arguments":{"url":"https://example.com/sales.xlsx","filename":"sales.xlsx"}}}'
```

## 5. The agent workflow — how to drive it

```
 File arrives (upload / URL) ─────────────────────────────────────────────────┐
 (an .xlsx to understand      │  AGENT (judgement): what question am I answering │
  or validate)                │                                                  │
                              └──────────────────────────────────────────────────┘
                                     │
   1. Ingest        xlmap_workbook_ingest  (base64 or url) → workbook_id, views[], anomalies[]
   2. Orient        xlmap_workbook_map      (sheet summaries, tables, defined names)
   3. Profile       xlmap_sheet_profile     (blocks, header.confidence, columns, anomalies)
   4. Decide        confidence high + clean → trust the view
                    low / multi_block / pivoted_wide → xlmap_grid_read, decide yourself
   5. Answer        xlmap_data_query  (select/where/group_by/aggregate)  or  xlmap_data_sql
   6. Locate/cite   xlmap_cell_search  /  xlmap_grid_read  (A1 addresses)
   (compare)        xlmap_workbook_diff  (base vs incoming: columns/rows/layout deltas)
```

**Golden rules for the agent:**
1. **Ingest first; carry the `workbook_id`.** Every read tool needs it. `views[]` from
   ingest are the table names for `xlmap_data_query` / `xlmap_data_sql`.
2. **Route on the flags, don't assume row 1.** Read `header.detected_row` and
   `anomalies` before querying. `header_not_row_1` and `low_header_confidence` mean
   the header is not where you'd guess.
3. **Totals are already excluded.** Detected total/subtotal rows are kept out of the
   query views, so `SUM` doesn't double count. Don't re-add them.
4. **Low confidence → read the raw grid.** `xlmap_grid_read` is the faithful fallback;
   the interpreted view is a convenience, not the truth.
5. **Diff reports facts, not verdicts.** Deciding whether a change is acceptable
   (against an expected template) is your job / a Layer 2 policy.
6. **The key is the tenant.** Ingest and query with the same key; a different key sees
   an empty store.

## 6. Reading tool results

Every result is a JSON object in **`structuredContent`** (with a `text` copy).

- **Ingest** → `{ workbook_id, status, filename, n_sheets, sheets[], views[], anomalies[] }`.
- **Map** → workbook-level: `sheets[]` summaries, `defined_names`, `excel_tables_index`,
  `cross_sheet_refs`, `anomalies`.
- **Profile** → one sheet: `blocks[]` each with `header{detected_row,confidence,signals}`,
  `columns[]` (`dtype`, `pct_empty`, `distinct_count`, `min/max`, `sample_values`,
  `number_format`), `total_rows[]`, `anomalies[]`.
- **Query** → `{ view, columns[], rows[][], row_count, has_more, sql_echo }`.
- **SQL** → `{ columns[], rows[] (objects), row_count, has_more }`.
- **Grid** → `{ range, truncated, cells[] }` each `{ addr, row, col, value, formula?, number_format? }`.
- **Diff** → `{ sheets{added,removed,renamed,reordered,visibility_changed}, per_sheet[], content }`.
- In BeX/OEL, address fields directly, e.g. `@profile.output.blocks[0].header.confidence`.

## 7. Error handling for the agent

| Situation | What you get | Agent should |
|---|---|---|
| Wrong / missing inbound key | HTTP `401`, JSON-RPC `-32001` "Unauthorized" | fix the `Authorization: Bearer` header (`EXCELMAP_API_KEY`) |
| Missing required argument | JSON-RPC `-32602` | supply it (e.g. `workbook_id`, `sheet`) and retry |
| Unknown tool name | JSON-RPC `-32601` | correct the tool name |
| Unknown workbook / sheet / view | Tool result with `isError:true` naming what's available | re-ingest, or use a name from the map |
| Non-SELECT SQL, or internal-table access | `isError:true` "read-only / not allowed" | use `xlmap_data_query`, or a plain SELECT over a view |
| Very large workbook (ingest slow/over budget) | `isError:true` or timeout | split the file, or wait for async ingestion (roadmap) |

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `401 Unauthorized` on every call | Missing/incorrect Bearer header, or the key was rotated out. |
| "Ingested, but query says view not found" | Use the exact `view_name` from `views[]` / the map — it encodes the workbook id. |
| Header looks wrong / off by a few rows | Read `header.detected_row` + `anomalies`; on `low_header_confidence` use `xlmap_grid_read`. |
| Aggregates look too big | You may be summing a total row from raw cells — query the **view** (totals excluded), not the grid. |
| "It worked, now my workbooks are gone" | You're using a **different Bearer key** — that's a different tenant store. |
| `structuredContent` empty in your client | Older MCP client — read the `text` content (same JSON). |
| Dates compare oddly | Dates are stored as ISO strings; range filters work lexically. |

---

## Appendix — Tool quick reference

11 tools, all prefixed `xlmap_`. Grouped as in the registry
(`src/tools/registry.ts`).

### Ingest & catalog (4)

| Tool | Purpose |
|---|---|
| `xlmap_workbook_ingest` | Ingest an `.xlsx` — base64 (sync) or URL (async job); build the map; create views. **Call first.** |
| `xlmap_workbook_status` | Poll an async (URL) ingest: `pending`/`parsing`/`ready`/`error`. |
| `xlmap_workbook_list` | List the tenant's ingested workbooks. |
| `xlmap_workbook_delete` | Delete a workbook and its store (irreversible). |

### Map & structure (2)

| Tool | Purpose |
|---|---|
| `xlmap_workbook_map` | Workbook-level map: sheet summaries, defined names, tables, cross-sheet refs, anomalies. |
| `xlmap_sheet_profile` | One sheet: blocks, header (row + confidence + signals), column profiles, total rows, anomalies. |

### Data access (4)

| Tool | Purpose |
|---|---|
| `xlmap_data_query` | Structured query over a block view (select/where/group_by/aggregate/order_by). Totals excluded. |
| `xlmap_data_sql` | Read-only `SELECT`/`WITH` over the block views. |
| `xlmap_grid_read` | Raw cells for an A1 range, verbatim (value/formula/number_format). |
| `xlmap_cell_search` | Find text cells containing a term, across sheets. |

### Compare (1)

| Tool | Purpose |
|---|---|
| `xlmap_workbook_diff` | Diff two workbooks: sheet/column/layout/anomaly deltas + row counts; with `align.rows.key_columns`, which specific rows/cells changed. |
