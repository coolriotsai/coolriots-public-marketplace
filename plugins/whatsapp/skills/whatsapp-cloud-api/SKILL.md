---
name: whatsapp-cloud-api
description: >
  Send and manage WhatsApp messages via the WhatsApp Cloud API MCP server. Use
  when the user wants to send a WhatsApp message or template, create/list message
  templates, check WhatsApp number health, or read incoming WhatsApp messages and
  delivery statuses. Triggers: "send a WhatsApp", "WhatsApp template", "message my
  customer on WhatsApp", "check WhatsApp delivery", "did my WhatsApp arrive",
  "create a WhatsApp template", "WhatsApp webhook events".
---

# WhatsApp Cloud API

Send WhatsApp messages and read inbound events through the `whatsapp` MCP tools.
The server is a stateless relay: it holds no tokens — every call carries the
number's credentials in `X-WA-*` headers (configured in the MCP client).

## Tools

| Tool | When |
| --- | --- |
| `whatsapp_messages_send_text` | Reply with free-form text **inside the 24h window** |
| `whatsapp_messages_send_template` | **Start** a conversation / send outside 24h window |
| `whatsapp_templates_list` | See templates and their approval status |
| `whatsapp_templates_create` | Create a template (then wait for approval) |
| `whatsapp_phone_get_info` | Check number health / quality / messaging tier |
| `whatsapp_messages_mark_read` | Blue-tick an inbound message |
| `whatsapp_events_get` | Read incoming messages + delivery/read/failed statuses |

## The one rule that trips everyone up: the 24-hour window

- A business may send **free-form text** to a user only within **24 hours** of that
  user's last message. Outside it, `send_text` fails with Graph `131047`.
- To **initiate** (or message after 24h), you must send an **approved template**
  (`send_template`). Check `whatsapp_templates_list` for one with `status: APPROVED`.
- `hello_world` is **not** on real numbers (Graph `131058`) — only Meta test numbers.

## Sending

1. **Free-form reply** (window open):
   `whatsapp_messages_send_text { to, body }` — `to` is digits only, e.g. `6592970121`.
2. **Template** (cold start):
   `whatsapp_messages_send_template { to, template_name, language, body_params: [...] }`
   where `body_params` fill `{{1}},{{2}}...` in order.
3. **Image-header template:** add `header_image: "<key>"` — an image from the catalog
   (`whatsapp_media_library_put` / `_list` to manage it), or `header_image_link` (any public URL) /
   `header_image_id` (media id). The image is chosen per send. (Catalog on enabled instances only.)

## "Did it arrive?"

A send returns a `wamid` = **accepted**, not delivered. To see the real outcome:
`whatsapp_events_get { }` (defaults to the configured number) and look for a
`statuses[]` entry (`sent`/`delivered`/`read`/`failed`). Inbound customer messages
show up there too, under `messages[]`.

## Creating a template

`whatsapp_templates_create { name, category, body_text, body_example_params, ... }`.
Use `{{1}},{{2}}` placeholders in `body_text` and pass sample values in
`body_example_params`. It returns immediately as `PENDING`; poll
`whatsapp_templates_list` until `APPROVED` (usually minutes–hours), then send it.

## Errors to recognize

- **190** — token expired/invalid → the client needs a fresh (System User) token.
- **131047** — outside the 24h window → use a template.
- **131058** — `hello_world` on a real number → use a real template.
- **Missing required header(s)** — the MCP client isn't sending `X-WA-*` headers.
