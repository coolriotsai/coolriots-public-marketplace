---
name: wordpress-overview
description: How to drive the WordPress MCP server — registering sites, the site selector, drafting and publishing content, uploading media, and designing pages with Elementor. Use whenever working with WordPress sites through the wp_* tools.
---

# Driving the WordPress MCP server

This server acts on **self-hosted WordPress sites** that the user has registered. It
exposes 20 tools, all prefixed `wp_`.

## The mental model

- The API key identifies an **account**. An account holds one or more **sites**.
- Credentials live on the server. You never see, send, or ask for a site URL,
  username or Application Password — except in `wp_site_register`, when the user is
  deliberately adding a new site.
- Every site-scoped tool takes `site`. Pass the label, the domain, or the `site_id`.
- `wp_site_list` shows each site's `egress` mode. `relay` means its calls go through a
  fixed-IP relay because the host blocks datacenter IPs. That is an operator setting —
  you cannot change it, and you do not need to.
- **Nothing you create is public.** Publishing is one explicit tool.

Start any session you are unsure about with `wp_site_list`.

## Registering a site

If the user has no sites registered, point them at the hosted page —
`https://wpmcp001.besca.app/register` — or collect the three values and call
`wp_site_register`:

- **Site URL** — must be HTTPS.
- **Username** — the WordPress *login name*. Not the display name, not the email.
- **Application Password** — from **Users → Profile → Application Passwords** in
  wp-admin. Not their login password. It must be pasted with its spaces.

If registration fails with `auth_header_stripped`, the credentials never reached PHP.
Give the user this `.htaccess` line rather than telling them their password is wrong:

```apache
SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1
```

## Writing content

```
wp_content_create   ->  always a DRAFT, returns the id
wp_content_update   ->  edit fields; will REJECT a status argument
wp_content_publish  ->  the only route to the public site
```

Use `type: "post"` or `type: "page"`. Before publishing, offer the user
`wp_content_preview` so a human can look at it. Do not publish unless the user has
asked for it in those terms — "write a page about X" is not a request to publish it.

`wp_content_delete` trashes by default. Only pass `permanent: true` if the user
explicitly asked for irreversible deletion.

## Designing pages with Elementor

Check first:

```
wp_elementor_status  ->  { available, installed, active, version, pro }
```

If `available` is false, say so. Do not fall back to writing HTML into an Elementor
page — the classic content field is not what Elementor renders, so the page would look
broken.

Build a page with `wp_elementor_page_create` (new draft page + layout in one call) or
replace an existing one with `wp_elementor_set`. **`wp_elementor_set` replaces the
entire layout** — read it with `wp_elementor_get` first if part of it must survive.

The layout format is sections → columns → widgets:

```json
{
  "sections": [
    {
      "background_color": "#f7f5f2",
      "padding": { "top": 60, "bottom": 60 },
      "columns": [{
        "width": 100,
        "widgets": [
          { "type": "heading", "text": "Autumn offer", "level": "h1", "align": "center" },
          { "type": "text", "html": "<p>Book by 31 October.</p>" }
        ]
      }]
    },
    {
      "columns": [
        { "width": 50, "widgets": [{ "type": "image", "media_id": 412, "alt": "Suite" }] },
        { "width": 50, "widgets": [{ "type": "button", "text": "Book now", "link": "https://example.com/book" }] }
      ]
    }
  ]
}
```

Widget types: `heading`, `text`, `image`, `button`, `spacer`, `divider`, `video`,
`html`, and `raw`.

**For any Elementor Pro widget, use `raw`:**

```json
{ "type": "raw", "widgetType": "form", "settings": { "form_name": "Enquiry" } }
```

Column widths in a section should total 100. Upload images with `wp_media_upload`
first and reference the returned id as `media_id` — better than hot-linking a `url`.

## Reading results

Read `structuredContent`, not the text copy. On failure, `isError` is true and
`structuredContent.error.reason` carries a stable code — branch on that, never on the
message.

| `reason` | What to do |
|---|---|
| `site_not_found` | Call `wp_site_list`; use a real label |
| `auth_failed` | The Application Password was revoked — ask the user to re-register |
| `auth_header_stripped` | Give the user the `.htaccess` fix above |
| `forbidden` | The WordPress account lacks the capability; needs Administrator |
| `not_found` | Wrong post id — re-read with `wp_content_list` |
| `elementor_missing` / `elementor_unsafe` | Report it; do not write HTML instead |
| `rate_limited` | Back off, retry once |
| `host_bot_challenge` | The hosting provider is blocking this server, not WordPress. Tell the user to ask their host (SiteGround: Anti-Bot AI) to exempt REST traffic. Never try to solve the CAPTCHA |

## Things to avoid

- Do not publish without being asked to.
- Do not pass `permanent: true` to a delete on your own initiative.
- Do not invent a `site` value; list them.
- Do not put a site's credentials into a prompt, a page body, or a tool argument other
  than `wp_site_register`.
- Do not assume Elementor exists — check.
