---
name: invoicenow
description: Use when sending Singapore GST InvoiceNow / Peppol e-invoices or submitting invoice data to IRAS (Corner 5) via the DataPost Access Point — building PINT SG documents, validating against C5 rules, submitting sales/purchase across data-flow types 1A/1B/2A/2B/3A/3B, activating GST InvoiceNow (C5), checking GST registration, and reading transmission status.
---

# InvoiceNow (GST InvoiceNow / Peppol) via DataPost

This server turns a **Canonical Invoice Model (CIM)** into **PINT SG** UBL
(`urn:peppol:pint:billing-1@sg-1`) + the **SBDH** envelope and transmits through the
**DataPost** Access Point to **Peppol** and/or **IRAS (Corner 5)**.

## Auth & tenancy
- Call `/mcp` with `Authorization: Bearer <key>`. **The key is your tenant** — its
  config, activation state, and logs are isolated by a hash of the key.
- The submitting business identity is the CIM `supplier` party (Peppol ID / UEN /
  GSTN) — put it on the document, not in separate arguments.

## IDs & formats
- **Peppol ID**: `<scheme>:<id>`, scheme `0195` for SG UEN (e.g. `0195:SGUEN199404610D`).
  For activation tools pass the full `peppolId` (URL-encoding is handled).
- **Document UUID**: identifies the invoice/credit note (`cbc:UUID` + SBDH
  `DOCUMENT_UUID`). **Transmission UUID**: unique per submission — use it with
  `invoicenow_status_get`.
- **GST categories** (line `gstCategory`): `SR, SRCA-S, SRCA-C, SRLVG, SRRC, SROVR-RS,
  SROVR-LVG, DS, ZR, ES33, ESN33, OS, NA`. A document is IRAS-required only if ≥1 line
  bears one of the prescribed (non-`OS`/`NA`) categories.

## Typical workflow
1. `invoicenow_rulebook_info` — confirm profile, categories, and that DataPost is configured.
2. `invoicenow_document_build` — preview the UBL/SBD and get the Document/Transmission UUID.
3. `invoicenow_document_validate` — check against IRAS C5 rules before sending.
4. Transmit:
   - **Sales**: `invoicenow_sales_submit`. Buyer has a Peppol ID → **Type 1A**
     (delivered on Peppol + copied to IRAS); no Peppol ID → **Type 2A/2B**
     (solution-extracted to IRAS). `peppolOnly=true` delivers on Peppol without the
     IRAS copy.
   - **Purchase**: `invoicenow_purchase_submit` with `channel` `peppol` (Type 1B) or
     `non-peppol` (Type 3A/3B), after the purchase is accepted for payment.
5. `invoicenow_status_get` — poll IRAS status (`Success/Failed/Retrying`) and record
   the acknowledgement id.

## Activation (once per business)
`invoicenow_c5_activate` returns a **CorpPass signing link**; the business
representative signs to complete activation. Manage with `_status`, `_deactivate`,
`_cancel`. GST InvoiceNow submission only works once the business is C5-activated.

## Wrongful-GST check
`invoicenow_gst_check` (by UEN / GST Reg No / NRIC) tells you if a supplier is truly
GST-registered — use it to catch wrongful GST charges before accepting a purchase.

## Errors
- Unknown tool → JSON-RPC `-32601`; missing argument → `-32602`; bad credentials →
  HTTP `401`.
- A tool that ran but failed (e.g. DataPost rejected the document, or C5 validation
  failed) returns a normal result with `isError: true` and the message — read it and
  fix the document, don't retry blindly.
