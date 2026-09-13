---
name: office-docs
description: Generate Word/PowerPoint/Excel/PDF files and fill Office templates via the office-docs MCP server, returning a temporary download link. Use when the user wants to produce a .docx, .pptx, .xlsx, or PDF, or fill a stored template with values.
---

# Office-Docs MCP — usage

This server turns **structured JSON** into Microsoft Office files (and PDF), stores them in
temporary storage, and returns a **download link**. It also fills **stored templates**.

## Auth model (read first)

- Identity is **email**. The MCP `Authorization: Bearer <cred>` is the caller's identity:
  - A **per-user API key** (`docs_…`) → owns the files/templates it creates.
  - A **gateway JWT** (OAuth/Claude connector) → same, resolved from the token's email.
  - The **admin key** → may call `docs_admin_user_create` to mint per-user keys.
- Users onboard themselves: **`/signup`** (email → magic link → API key), or add the `/mcp` URL as
  a **Claude OAuth connector** (no key). An admin can also provision a key with
  `docs_admin_user_create`. No password login.

## Creating documents (structured JSON only)

- `docs_word_create` — `blocks[]` of `heading` / `paragraph` / `bullet` / `table` / `page_break`.
- `docs_powerpoint_create` — `slides[]` of `{ title, bullets[], notes }`.
- `docs_excel_create` — `sheets[]` of `{ name, columns[], rows[][] }`.
- Add `"pdf"` to `output_formats` to also get a PDF (e.g. `["docx","pdf"]`).
  **PDF is a re-render of the content model, not a themed conversion** — layout is clean but
  will not match a designer template. PDF is not available for template renders.

## Download modes

- `download_mode: "authenticated"` (default) → a `/download/<id>?code=<code>` link. The
  `download_code` is returned **once** — surface it to the user; it is not recoverable later.
  `max_downloads` (default 1, single-use) and `expires_in_seconds` (default 24h, max 7d) apply.
- `download_mode: "presigned"` → a direct, time-limited R2 URL needing no code (only if the
  deployment is configured for it).

## Templates (fill placeholders)

1. `docs_template_create` — upload a designer-authored template (`content_base64`) that carries
   the theme/slide master. Word/PowerPoint use `{placeholder}`, `{#loop}…{/loop}`,
   `{#cond}…{/cond}`; Excel uses `${placeholder}`. Returns the discovered `placeholders[]`.
2. `docs_template_get` / `docs_template_list` — inspect available placeholders.
3. `docs_template_render` — pass `data` mapping placeholders to values (arrays drive loops).
   Missing placeholders are reported **before** rendering. Returns a download link.

## Layout-driven decks (Model B — PowerPoint only)

For AI-composed decks from a branded `.pptx` master (no tags needed):

1. `docs_deck_inspect` — returns the master's **layout catalog** (each layout's name, fields, and
   a description of what it's for).
2. `docs_deck_create` — pass `slides:[{ layout, title?, subtitle?, body?[], body2?[] }]`; each slide
   picks a layout and the master's branding is inherited. Any number of slides. Returns a link.

Model A (`docs_template_render`) = fill fixed `{tags}`; Model B = choose layouts per slide.

## Tips

- `filename` is the base name **without** extension.
- Results are in `structuredContent` — read `files[].download_url` (and `files[].download_code`).
- A tool that fails its business logic returns `isError:true` with a message; fix inputs and retry.
