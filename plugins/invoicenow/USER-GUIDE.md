# InvoiceNow MCP — User Guide

Send Singapore GST InvoiceNow / Peppol e-invoices and submit invoice data to IRAS
(Corner 5) through the DataPost Access Point — from Claude, any MCP client, or BeX.

## 1. What it does
Turns your invoice data into compliant **PINT SG** e-invoices, delivers them on the
**Peppol/InvoiceNow** network, and submits the required copy to **IRAS**. It handles
all six IRAS data-flow types, C5 activation, GST-registration checks, and status.

## 2. Get a key
Ask your administrator for an `INVOICENOW_API_KEY`. **Your key identifies your
company (tenant)** — keep it secret; each business gets its own key.

## 3. Connect
- **Claude Code:** `/plugin install invoicenow`.
- **Raw MCP:** POST to `https://invnowmcp001.besca.app/mcp` with
  `Authorization: Bearer <key>`. Check `GET /health` first.
- **BeX Mind / Ops:** register the `/mcp` URL as an MCP connection (bearer auth); the
  tools appear as OpCode tool steps / Ops capabilities.

## 4. One-time: activate GST InvoiceNow (C5)
Your business must be on InvoiceNow (with a Peppol ID) and **C5-activated**:
1. Call `invoicenow_c5_activate` with your `peppolId` (and a signer name/email).
2. Open the returned **CorpPass signing link** and sign as an authorised person.
3. Check `invoicenow_c5_status` until active. Submissions work only after this.

## 5. Send a sales invoice (worked example)
Call `invoicenow_sales_submit` with a `document`:
```json
{
  "documentType": "invoice",
  "id": "INV-2025-0001",
  "issueDate": "2025-01-27",
  "currency": "SGD",
  "supplier": { "registrationName": "Libero Done Pte Ltd", "peppolId": "SGUEN199404610D", "gstn": "M90312345A" },
  "customer": { "registrationName": "Nulla Pte Ltd", "peppolId": "SGTSTC5TestS01" },
  "lines": [ { "name": "Apples", "quantity": 10, "unitPrice": 90, "gstCategory": "SR", "gstPercent": 9 } ],
  "taxSubtotals": [ { "taxableAmount": 900, "taxAmount": 81, "gstCategory": "SR", "gstPercent": 9 } ]
}
```
- Buyer **has** a Peppol ID → **Type 1A**: delivered on Peppol **and** copied to IRAS.
- Buyer **has no** Peppol ID → **Type 2A**: submitted to IRAS (send the PDF/email
  separately). Set `peppolOnly: true` to deliver on Peppol without the IRAS copy.

Tip: run `invoicenow_document_validate` first to catch C5 rule errors, and
`invoicenow_document_build` to preview the XML.

## 6. Submit a purchase
After you accept a supplier invoice for payment, call `invoicenow_purchase_submit`
with `channel: "peppol"` (received via InvoiceNow, Type 1B) or `"non-peppol"`
(PDF/email/EDI, Type 3A). Use `invoicenow_gst_check` on the supplier's GSTN first to
avoid claiming GST from a non-registered supplier.

## 7. Read the result
Each submit returns `flow`, `documentUuid`, `transmissionUuid`, and the DataPost
response. Poll `invoicenow_status_get` with the `transmissionId` for the IRAS
`irasStatus` (`Success/Failed/Retrying`) and the acknowledgement id — keep these for
your records.

## 8. Built-in guided prompts
The server ships four MCP prompts (your client's "prompts" menu, or `prompts/list`):
**getting_started**, **build_and_validate**, **submit_document**, **check_status**.
They walk you through the safe **build → validate → submit** order and always confirm
before the irreversible submission to IRAS — start there if you're unsure.

## 9. Troubleshoot
- **`isError: true` with a message** — the document was rejected (e.g. C5 rule
  failure or DataPost validation). Read the message, fix the document, resubmit.
- **HTTP 401** — bad/missing key.
- **`datapost_configured: false` in `invoicenow_rulebook_info`** — the server has no
  DataPost credentials set; contact your administrator.
- **Submission rejected before activation** — complete C5 activation (step 4).

> Preparation and transmission support only. You remain responsible for filing GST
> returns and for the accuracy of the data submitted.
