# uraspace — User & Integration Guide

How to connect the URA SPACE MCP server to Claude or BeX and use it to look up Singapore
property information by address — planning decisions, Master Plan zoning, land tenure and
land betterment charge rates. For the tool-by-tool reference see
[`DOCUMENTATION.md`](./DOCUMENTATION.md); for development rules see [`CLAUDE.md`](./CLAUDE.md).

> **Integrating, or just using?** This guide covers integration — BeX Mind OpCode steps,
> BeX Ops connectors, raw MCP, the error contract. If you only want to connect Claude and
> ask about properties, read [`END-USER-GUIDE.md`](./END-USER-GUIDE.md) instead.

> This is a **read-only, stateless wrapper** over URA SPACE's own map APIs. It stores
> nothing: no addresses, no lookups, no results. It holds **no upstream credential** —
> URA's endpoints are public and the OneMap token used for geocoding is minted by URA's
> own proxy. The only secret involved is the inbound key that gates `/mcp`. You supply an
> address; the server returns what URA SPACE would show for it.

---

## 1. What this server is (and is not)

| It does | It does not |
|---|---|
| Resolve a Singapore address, building name or postal code to a location | Cover anywhere outside Singapore |
| Return every planning decision on record for a site since 1990 | Return decisions before 1990, or lodgments before 2011 (URA has not digitised them) |
| Return Master Plan land use, gross plot ratio, planning area | Tell you whether a specific proposal would be approved |
| Return land tenure — freehold/leasehold, commencement, duration | Return ownership or the owner's name |
| Return land betterment charge sector and rates by use group | Compute a betterment charge payable for a scheme |
| Give you the identifiers for a decision notice | Fetch or pay for the decision notice PDF (it is gated) |
| Write nothing, anywhere — every tool is read-only | Submit anything to URA |

**Division of labour:** the server does deterministic retrieval; the agent decides which
address the user meant, which tool answers the question, and how to read a decision
history in context.

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://uramcp001.besca.app/mcp` |
| **Service** | `uraspace-mcp-server` (Cloudflare Worker) |
| **Transport** | MCP over Streamable HTTP (JSON-RPC 2.0) |
| **Inbound auth** | `Authorization: Bearer <key>` — secret name **`URA_API_KEY`** (comma-separate for rotation). Also accepts `x-api-key`. |
| **Upstream creds** | **None.** URA SPACE map APIs are public; the OneMap token is minted by URA's proxy. |
| **Health** | `GET https://uramcp001.besca.app/health` — open, no auth |
| **Tools** | **7**, all prefixed `ura_` |
| **State** | None. No KV/R2/D1/DO bindings; zero retention. |
| **Version** | `version` / `commit` / `builtAt` from `/health` — see [VERSIONING.md](../../docs/VERSIONING.md) |
| **Wraps** | URA SPACE (`eservice.ura.gov.sg`, `maps.ura.gov.sg`) + OneMap |
| **Coverage** | Planning decisions from 1990; lodgment decisions from 2011 |

## 3. The one thing to get right — check `resolved_address`

Every tool takes **free text** and geocodes it, then works at the best match. It never
refuses an ambiguous address; it picks one and tells you which.

So the failure mode is not an error — it is a **confident answer about the wrong
building**. Every response carries:

- `resolved_address` — the address actually used, and
- `other_matches` — the runners-up.

**Always read `resolved_address` back to the user**, and if it is not what they meant,
re-run with one of `other_matches` verbatim. When the address is vague ("Anson Road",
"the Orchard mall"), call `ura_address_search` first and let the user choose.

## 4. Setup — pick your integration path

### 4.1 Set / rotate the inbound key

```bash
cd servers/uraspace
npx wrangler secret put URA_API_KEY --env production
```

Paste one key, or several comma-separated for rotation / per-client revocation:
`bex-prod-key,claude-desktop-key`. While the secret is unset, `/mcp` is **open** — fine
for local dev, never for production. `/health` reports which mode is live
(`"auth":"bearer"` vs `"auth":"open"`).

### 4.2 Upstream credentials

None to provide. Nothing to configure.

### 4.3 As a Claude plugin (recommended)

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install uraspace
```

The plugin registers the hosted endpoint and ships the `uraspace` skill, which teaches the
agent which tool answers which question and how to read decision history. Supply the
Bearer key when prompted for the connector's credentials.

### 4.4 As a raw MCP endpoint

Paste into any MCP client that speaks Streamable HTTP:

```json
{
  "mcpServers": {
    "uraspace": {
      "type": "http",
      "url": "https://uramcp001.besca.app/mcp",
      "headers": { "Authorization": "Bearer YOUR_URA_API_KEY" }
    }
  }
}
```

For a client that cannot send headers (e.g. the Claude.ai custom-connector dialog), use
the URL-key route `https://uramcp001.besca.app/mcp/k/<key>` with a **dedicated,
independently revocable** key — a key in a URL can appear in request logs, so never use
the shared BeX key there.

### 4.5 In BeX Mind (OpCode tool step)

Register the L1 MCP connection (Platform → AI Lab → MCP Builder, or bex-server CRUD at
`/cm/redis/mcp-connections/:org/:sub`):

```jsonc
{
  "connection_name": "URA SPACE",
  "server_url":      "https://uramcp001.besca.app/mcp",
  "transport":       "streamable_http",
  "timeout_ms":      30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.<connection_id>.bearer_token" }
}
```

The key itself goes to the org's BeX Vault at `mcp.<connection_id>.bearer_token`; L1 keeps
only the `*_ref` pointer. Then, in an opcode:

```json
{
  "id": "property_history",
  "kind": "tool",
  "protocol": "mcp",
  "tool_ref": { "connection_id": "uraspace", "tool_name": "ura_planning_decisions_list" },
  "inputs": { "address": "@input.address" }
}
```

Read outputs downstream by field:

```
@property_history.output.resolved_address
@property_history.output.decision_count
@property_history.output.decisions[0].description
```

### 4.6 In BeX Ops (source connector)

```bash
POST /api/v1/bexo/config/source/connect
{ "source_type": "mcp", "url": "https://uramcp001.besca.app/mcp" }
```

BeX runs `tools/list` and drafts one Capability per tool (7), each with its input schema
taken from the tool's `inputSchema`.

### 4.7 Verify setup

```bash
curl -s https://uramcp001.besca.app/health
```

```json
{
  "status": "ok",
  "server": "uraspace-mcp",
  "version": "1.0.0",
  "protocolVersion": "2025-06-18",
  "auth": "bearer",
  "retention": "none",
  "tools": 7,
  "tool_prefix": "ura_",
  "read_only": true
}
```

One real call:

```bash
curl -s -X POST https://uramcp001.besca.app/mcp \
  -H "Authorization: Bearer $URA_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{
        "name":"ura_planning_decisions_list",
        "arguments":{"address":"40 West Coast Grove"}}}'
```

## 5. The agent workflow — how to drive it

```
        user asks about a Singapore property
                     |
        address clear and specific?
           |                    |
          no                   yes
           |                    |
   ura_address_search           |
   (user picks one)             |
           \                   /
            \                 /
             v               v
        which question is being asked?
             |
   +---------+-----------+-------------+--------------+
   |         |           |             |              |
 "what     "tell me    "what can    "freehold or   "charge
  was       about       be built     leasehold?"    rates?"
  built?"   it"         here?"           |              |
   |         |           |               |              |
   v         v           v               v              v
 decisions  profile    zoning        land_tenure   betterment
 _list      _get       _get          _get          _charge_get
   |         |           |               |              |
   +---------+-----------+---------------+--------------+
                     |
        check resolved_address, then answer
```

**Golden rules**

1. **Read back `resolved_address`.** If it is not what the user meant, re-run with a
   string from `other_matches`. This is the single most common way to be confidently wrong.
2. **Prefer `ura_property_profile_get` for open questions.** One call instead of four.
   Use the narrow tools when the user asked one specific thing.
3. **Quote `description`, not just `application_type`.** The description is the full
   submitted proposal and is what actually answers "what was done here".
4. **`decision_type` is the outcome.** "Written Permission" = approved; "Notice of
   Refusal" = refused. A refusal does not mean the work happened.
5. **Empty ≠ nothing ever happened.** No decisions means nothing on record **since 1990**.
   Pass on `coverage_note`.
6. **`gross_plot_ratio: "LND"` is landed housing**, not a missing number. URA gazettes no
   numeric plot ratio for landed.
7. **Two polygons per site is normal** — the estate and the plot. Decisions for
   neighbouring units can appear; check each decision's `address` and `lot_no` before
   attributing it to the user's unit.
8. **For an apartment, pass `floor` and `unit`** to `ura_land_tenure_get`, or you get the
   underlying land lot rather than the strata lot.
9. **Never present this as authoritative.** For legal or transactional use, tell the user
   to confirm on URA SPACE.

## 6. Reading tool results

Every tool returns both:

- **`structuredContent`** — a JSON object. Use this. BeX maps it straight to the step
  output, so OEL can address fields directly.
- **`content[0].text`** — the same object pretty-printed, for clients that only read text.

Output keys are `snake_case`. Decisions are sorted **newest first**.

```jsonc
{
  "resolved_address": "40 WEST COAST GROVE WEST COAST GARDENS SINGAPORE 127851",
  "other_matches": [],
  "development_polygon_ids": ["MK05-A174", "MK05-D499"],
  "decision_count": 1,
  "decisions": [
    {
      "decision_date": "2010-04-29",          // ISO; decision_date_raw is URA's "29-APR-2010"
      "decision_type": "Written Permission",   // the outcome
      "application_type": "Addition/Alteration to Landed Housing",
      "application_group": "AA",               // NE|AA|CU|SD|EW|DM
      "group_label": "Additions & Alterations",
      "description": "PROPOSED ADDITIONS & ALTERATIONS TO THE EXISTING 2-STOREY …",
      "decision_no": "P220210-03E2-Z000",
      "lot_no": "MK05 3726X",
      "profile_id": "258423",
      "notice_available": true
    }
  ],
  "coverage_note": "Excludes planning decisions before 1990 …"
}
```

In BeX/OEL: `@step.output.decisions[0].description`, `@step.output.decision_count`,
`@step.output.land_tenure.lot_tenure`.

**Decision notices.** `decision_no` + `profile_id` identify URA's decision notice PDF.
That document is gated/paid, so this server returns the identifiers rather than the file;
hand them to the user with a pointer to URA SPACE.

## 7. Error handling

| Situation | What you get | Agent should |
|---|---|---|
| Address matches nothing | Result with `isError: true`, message naming the query | Ask for a postal code or a more complete address. Do not retry the same string. |
| URA upstream down / slow | Result with `isError: true`, `... failed: timed out after 12000ms` | Tell the user URA SPACE is not responding; retry once, then stop. |
| Unknown tool name | JSON-RPC error `-32601` | Fix the tool name — check `tools/list`. |
| Missing required argument | JSON-RPC error `-32602` | Supply the named parameter. |
| Wrong / missing Bearer key | HTTP `401` | Fix the connection credential; this is config, not a data problem. |
| Section unavailable in a profile | That key is `null` (e.g. `land_tenure: null`) | Report the sections you did get; say which was unavailable. |
| Decisions section failed inside a profile | `planning_decisions.error` set, `decisions: []` | Report the rest of the profile and name what failed. |

Business failures are always **closed outcomes** — HTTP 200 with `isError: true` — never
HTTP 500. In BeX Ops they map to `upstream_error`; in BeX Mind to `MCP_TOOL_ERROR`.

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `401 Unauthorized` on every call | `URA_API_KEY` is set on the Worker but the client sends no/incorrect `Authorization: Bearer`. Check the Vault ref in BeX, or the `headers` block in your MCP client config. |
| `/health` says `"auth":"open"` in production | The secret was never set. `npx wrangler secret put URA_API_KEY --env production`, then redeploy. |
| Everything returns "upstream response was not JSON" | `maps.ura.gov.sg` dropped the browser `User-Agent` header — it answers HTTP 200 with an empty body. The client sets one; if you forked it, keep it. |
| Right address, wrong building's history | The geocoder matched a POI or a neighbour. Check `resolved_address` / `other_matches`, re-run with an exact string, or use a postal code. |
| Decisions listed that are not this unit | Normal — the estate polygon is included. Filter on each decision's `address` / `lot_no`. |
| No decisions for an obviously old building | Coverage starts at 1990. Not a bug. |
| Tenure is `null` for a valid address | The match was a POI with no postal code. The server retries from the nearest match that has one — `tenure_looked_up_from` names it. If still null, URA/OneMap holds no title record for it. |
| `version` on `/health` is behind `package.json` | The deploy did not rebuild. `npm run build && npx wrangler deploy --env production`. |

## Appendix — Tool quick reference

All 7 tools are read-only and take an `address` (except `ura_address_search`, which takes
`query`). Free text is fine: street address, building name, or 6-digit postal code.

### Lookup

| Tool | Purpose |
|---|---|
| `ura_address_search` | Match Singapore addresses and return coordinates. Use to disambiguate before the others. Optional `limit` (1–20, default 10). |

### Planning history

| Tool | Purpose |
|---|---|
| `ura_planning_decisions_list` | Every planning decision on record for the site — date, outcome, application type, full proposal text, decision number, lot number. Optional `application_types` (`NE`/`AA`/`CU`/`SD`/`EW`/`DM`) and `from_year`. |

### Property attributes

| Tool | Purpose |
|---|---|
| `ura_property_profile_get` | Zoning + planning boundary + tenure + betterment charge + all decisions, in one call. Optional `include_land_betterment_charge` (default true). |
| `ura_zoning_get` | Master Plan land use, detailed land use, gross plot ratio, planning area / region / subzone. |
| `ura_land_tenure_get` | Lot number, tenure type, lease commencement and duration. Pass `floor` + `unit` for a strata unit. |
| `ura_betterment_charge_get` | LBC sector and rate table by use group A–H, SGD per m² GFA. Optional `periods` (1–24, default 3). |

### Comprehensive attributes (for valuation)

| Tool | Purpose |
|---|---|
| `ura_property_attributes_get` | Every attribute URA holds, as one flat key-value map: site area in m² and sq ft, zoning and plot ratio, planning area, tenure and title, LBC rates per use group, and a planning-history summary. **Keys vary by property** — an absent key means URA holds nothing for it, never zero. Optional `include_raw_layers` (default true) adds the untouched per-layer data. |
