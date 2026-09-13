---
name: uraspace
description: Look up Singapore property information from URA SPACE by address — planning decisions (redevelopment history), Master Plan zoning and gross plot ratio, land tenure (freehold/leasehold, lease commencement and duration), and land betterment charge rates. Use whenever the user asks what has been built, altered or approved on a Singapore property, what a site is zoned for, its plot ratio, whether it is freehold or leasehold, how much lease is left, or which planning area it sits in. Also triggers on "URA SPACE", "planning decision", "written permission", "development register", "A&A approval", "plot ratio", "land betterment charge", or a Singapore address / 6-digit postal code with a property question.
---

# URA SPACE — Singapore property lookup

Seven read-only tools over [URA SPACE](https://eservice.ura.gov.sg/maps/index.html), the
Urban Redevelopment Authority's map portal. Everything is keyed by **address**.

## Choosing a tool

| The user wants | Call |
|---|---|
| What has been built / altered / approved on a site | `ura_planning_decisions_list` |
| A whole picture of a property | `ura_property_profile_get` |
| What the site may be used for, how densely | `ura_zoning_get` |
| Freehold or leasehold, lease left | `ura_land_tenure_get` |
| Development/betterment charge rates | `ura_betterment_charge_get` |
| To disambiguate a vague address first | `ura_address_search` |
| Site area, or a full data set for valuation | `ura_property_attributes_get` |

Prefer `ura_property_profile_get` when the question is open-ended ("tell me about
this property") — it is one call instead of four. Use the narrow tools when the
user asked one specific thing.

## Golden rules

1. **Check `resolved_address` before you report anything.** Every tool geocodes
   free text and uses the best match. If it is not the property the user meant,
   look at `other_matches` and re-run with one of those strings verbatim. Silently
   reporting the wrong building is the main failure mode.
2. **`description` is the useful field on a decision.** It is the full submitted
   proposal — "PROPOSED ADDITIONS & ALTERATIONS TO THE EXISTING 2-STOREY
   INTERMEDIATE TERRACE DWELLING HOUSE WITH PROVISION OF AN ATTIC". Quote or
   summarise it; do not just report the application type.
3. **`decision_type` is the outcome, not the application.** "Written Permission"
   means approved; "Notice of Refusal" means refused. A refusal in the list does
   **not** mean the work happened. Say which is which.
4. **Coverage starts at 1990.** Decisions before 1990, and lodgment decisions
   before 2011, are not digitised. An empty list means "nothing on record since
   1990", never "nothing was ever built". Say so, and pass on `coverage_note`.
5. **A `gross_plot_ratio` of `"LND"` is not a number.** It marks landed housing,
   for which URA gazettes no numeric plot ratio. Report it as "landed housing —
   no numeric plot ratio published", not as a missing value.
6. **Two polygons per site is normal.** `development_polygon_ids` usually holds
   the wider estate and the specific plot, so decisions for neighbouring units in
   the same development can appear. Check each decision's `address` and `lot_no`
   before attributing it to the user's unit.
7. **For an apartment, pass `floor` and `unit`** to `ura_land_tenure_get` to get
   the strata lot. Without them you get the underlying land lot, whose tenure may
   differ from what the owner holds.
8. **`site_area_sqm` is not a surveyed land area.** It is the smallest URA
   development-control polygon covering the point. Check `development_polygon_count`:
   if it is `1` on a landed property, no plot-level polygon exists and the area almost
   certainly covers neighbouring houses too. Say so rather than quoting it as the
   property's land area. For a real parcel area the user needs an SLA title search on
   `lot_no`.
9. **Not authoritative.** This mirrors URA SPACE for information. For anything
   legal or transactional, tell the user to confirm on URA SPACE itself.

## Reading results

Every tool returns `structuredContent` — a JSON object — plus a text copy.
Decisions come newest first. Useful fields:

- `decisions[].decision_date` — ISO date; `decision_date_raw` is URA's own format.
- `decisions[].application_group` — `NE` new erection, `AA` additions &
  alterations, `CU` change of use, `SD` subdivision, `EW` earthworks,
  `DM` demolition. `group_label` is the readable form.
- `land_tenure.lot_tenure` — `ESTATE IN FEE SIMPLE` is freehold;
  `LEASEHOLD ESTATE` with `commencement_date` + `lease_duration` lets you work
  out the remaining term.
- `land_betterment_charge.rates_by_period[0]` — current rates, SGD per m² of GFA
  by use group A–H.

## Decision notices

A decision carries `decision_no` and `profile_id`, which together identify URA's
decision notice PDF. That document is gated/paid and this server does **not**
fetch it — hand the user the two identifiers and point them at URA SPACE.

## Errors

A business failure comes back as a normal result with `isError: true` and a
message — an address that matches nothing, or a URA outage. Read the message and
tell the user plainly; do not retry an address that matched nothing, ask for a
postal code instead.
