---
name: excel-mapper-overview
description: How to drive the Excel Mapper MCP server — ingest a workbook, read its structural map, and query it without loading the whole sheet. Use when working with .xlsx data through the excel-mapper tools.
---

# Excel Mapper — how to use it

Excel Mapper is **Layer 1**: a sensor + query engine. It turns an `.xlsx` into a
**map** and a **queryable store**. You (Layer 2) decide what to trust and what to
read. Do not ask it to interpret business meaning — it reports structure and data.

## The loop: map → decide → query → (raw-read)

1. **Ingest.** `xlmap_workbook_ingest` with `file_base64` (or `url`) + `filename`.
   Keep the returned `workbook_id` and `views[]`. Read the `anomalies[]` it returns.
2. **Orient.** `xlmap_workbook_map` for sheet summaries; `xlmap_sheet_profile` for a
   sheet's blocks, header, columns, and anomalies.
3. **Decide from the evidence:**
   - `header.confidence ≥ ~0.75` and no blocking anomaly → trust the view; go query.
   - `low_header_confidence`, `multi_block_sheet`, or `pivoted_wide` → `xlmap_grid_read`
     the top rows / region and decide the structure yourself before querying.
4. **Query.** `xlmap_data_query` (structured) or `xlmap_data_sql` (read-only SQL) over
   a block's `view_name`. Detected total/subtotal rows are already excluded, so
   aggregates don't double count. Address columns by their **label** or `c0,c1,…`.
5. **Cite.** Results map back to A1 addresses via `xlmap_grid_read`.

## Anomaly flags → what to do

| Flag | Do |
|---|---|
| `header_not_row_1` | Use `header.detected_row`, not row 1. |
| `low_header_confidence` | `xlmap_grid_read` the header band; decide yourself. |
| `multi_block_sheet` | Pick the right block `view_name` before querying. |
| `pivoted_wide` | Periods are columns; don't sum across them — reshape in Layer 2. |
| `mixed_type_column` | `dtype=mixed`; cast in SQL or read raw. |
| `total_rows_present` | Leave `include_totals` off (default) — already excluded. |
| `hidden_sheet` | Confirm intent before relying on it. |

## Comparing two workbooks

Ingest both, then `xlmap_workbook_diff(base_workbook_id, revision_workbook_id)`. It
reports FACTS — added/removed/renamed sheets & columns, header/layout moves, row
count deltas, anomaly deltas. Add `align.rows.key_columns` (e.g. `["InvoiceNo"]`) to
also get **which** rows were added/removed and **which cells changed** for matched
rows (`content.cells_changed`). Deciding whether a change is *acceptable* is your job
(e.g. against an expected-template tolerance policy).

For a large file, ingest by **URL** (async): `xlmap_workbook_ingest({url})` returns
`pending`; poll `xlmap_workbook_status` until `ready` before profiling/querying.

## Auth

The Bearer key you connect with **is your tenant**. Your workbooks are isolated to
that key. Never expect to pass a tenant id in arguments.
