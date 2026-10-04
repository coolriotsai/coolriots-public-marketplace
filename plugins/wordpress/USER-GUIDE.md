# wordpress — User & Integration Guide

How to connect the WordPress MCP server to Claude or BeX, register your sites, and
drive the 20 tools it exposes: content, media, taxonomy, Elementor page design, and
publishing. For the tool-by-tool reference see [`DOCUMENTATION.md`](./DOCUMENTATION.md);
for development rules see [`CLAUDE.md`](./CLAUDE.md).

> **Stateful and multi-site.** You register each WordPress site once through a hosted
> page and get one API key back. The server keeps custody of your Application
> Passwords, encrypted at rest, so tool calls carry only a site name — never a URL,
> username or password. One key can drive many sites.

---

## 1. What this server is (and is not)

| It does | It does not |
|---|---|
| Read and write posts and pages over the WordPress REST API | Install, update or activate plugins and themes |
| Upload to and search the media library | Manage users, roles or site settings |
| Read and create categories and tags | Edit theme files, run SQL, or touch the filesystem |
| Design pages with Elementor from a compact layout spec | Render or screenshot the resulting page |
| Publish, schedule, unpublish, and produce preview links | Publish as a side effect of any edit |
| Hold per-site credentials so they never appear in a prompt | Return a stored Application Password, ever |

The division of labour: **you** decide what to write and when it should go live; the
server turns that into deterministic, verified REST calls and refuses anything outside
the account's own sites.

## 2. Quick facts

| | |
|---|---|
| **Endpoint** | `https://wpmcp001.besca.app/mcp` |
| **Register** | `https://wpmcp001.besca.app/register` (open, self-service) |
| **Service** | `wordpress-mcp-server` (Worker `wordpress-mcp-server-prod`) |
| **Transport** | MCP over Streamable HTTP (JSON-RPC 2.0) |
| **Inbound auth** | Bearer, one key per account, issued at registration. Admin API gated separately by `WORDPRESS_ADMIN_KEY` |
| **Upstream creds** | WordPress Application Password per site, AES-GCM encrypted in KV under `TOKEN_ENC_KEY`. Never a tool input |
| **Health** | `GET https://wpmcp001.besca.app/health` — open, no auth |
| **Tools** | 20, all prefixed `wp_` |
| **State** | Account and site records until their owner deletes them. No content is cached |
| **Version** | `version`, `commit`, `builtAt` from `/health` — see [VERSIONING.md](../../docs/VERSIONING.md) |
| **Wraps** | WordPress REST API v2 (`/wp-json/wp/v2/…`) + Elementor post meta |
| **Egress** | Direct from Cloudflare by default. Sites on a host that blocks datacenter IPs can be routed through a fixed-IP relay — opt-in per site, set by an operator |

## 3. The one thing to get right: Application Passwords

This is not your WordPress login password, and using the login password will fail.

1. Sign in to your site's `/wp-admin`.
2. **Users → Profile**, scroll to **Application Passwords**.
3. Name it (e.g. `bex-agent`) and click **Add New Application Password**.
4. Copy the `xxxx xxxx xxxx xxxx xxxx xxxx` value. WordPress shows it once.

Three things that trip people up:

- **Use the login name**, not the display name and not the email address.
- **Keep the spaces** when pasting the password.
- If the **Application Passwords** section is missing, the site is not being served
  over HTTPS, or a security plugin has disabled the feature.

Revoking the password from that same screen instantly cuts off this server's access
without touching your login.

> On Apache/CGI hosting the `Authorization` header is sometimes stripped before PHP
> sees it, which looks exactly like a wrong password. If registration fails with
> `auth_header_stripped`, add this above the WordPress rules in `.htaccess`:
> ```apache
> SetEnvIf Authorization "(.*)" HTTP_AUTHORIZATION=$1
> ```

## 3b. If your host blocks the server

Some hosts challenge requests coming from datacenter IP ranges before they ever reach
WordPress. **SiteGround's Anti-Bot AI** does this, and because this server runs on
Cloudflare it always calls from such a range.

This takes two forms. SiteGround's CAPTCHA returns **HTTP 200** with an HTML redirect to
`/.well-known/sgcaptcha/` — nothing looks like an error, the body simply is not JSON —
and registration fails with `host_bot_challenge`. Other hosts return a plain **403** to
the datacenter IP, which makes `/wp-json` look like no REST API (`rest_api_disabled`).
Either way the message names the cause rather than blaming your credentials.

Two ways forward:

1. **Ask the host to exempt REST API traffic.** On SiteGround, ask support to allowlist
   the user agent `bex-wordpress-mcp/1.0`. A user-agent rule survives IP changes; an IP
   allowlist will not, because the server calls from a large rotating pool.
2. **Use a fixed-IP relay.** An operator runs the small relay in
   `servers/wordpress/egress` on a box with a static IP the host tolerates, and marks
   your site `egress: "relay"`. Registration detects this automatically: if the direct
   attempt is blocked (a CAPTCHA, or a 403 on the server's datacenter IP) and a relay is
   configured, it retries through the relay and
   records the site accordingly.

Relaying is **per site**, never global — otherwise every tenant's traffic would cross one
operator's connection. `wp_site_list` shows each site's `egress` mode.

## 4. Setup — pick your integration path

### 4.1 Register your first site

Open <https://wpmcp001.besca.app/register>, fill in the site URL, your WordPress login
name and the Application Password, and submit. The server calls your site to verify
the credentials, then issues an API key.

**Copy the key immediately — it is shown once and cannot be recovered.**

Nothing is stored if verification fails, so a typo costs you nothing.

Headless equivalent:

```bash
curl -s -X POST https://wpmcp001.besca.app/register \
  -H 'Content-Type: application/json' -H 'Accept: application/json' \
  -d '{
    "url": "https://example.com",
    "username": "yourlogin",
    "app_password": "xxxx xxxx xxxx xxxx xxxx xxxx",
    "label": "Company blog"
  }'
```

### 4.2 Add more sites to the same key

Return to the register page and paste your existing key into the **Existing API key**
field, or pass `"api_key": "wp_…"` in the JSON body. You can also use the
`wp_site_register` tool once connected — same validation, same result.

### 4.3 As a Claude plugin

```
/plugin marketplace add coolriots/BeX-Orchestration-MCP-Servers
/plugin install wordpress
```

### 4.4 As a raw MCP endpoint

```json
{
  "mcpServers": {
    "wordpress": {
      "type": "http",
      "url": "https://wpmcp001.besca.app/mcp",
      "headers": { "Authorization": "Bearer wp_YOUR_KEY" }
    }
  }
}
```

Clients that cannot set headers may use `https://wpmcp001.besca.app/mcp/k/wp_YOUR_KEY`.
Prefer the header — a key in a URL ends up in logs and history.

### 4.5 In BeX Mind (OpCode tool step)

Register the L1 MCP connection:

```jsonc
{
  "connection_id":   "wordpress-mcp",
  "connection_name": "WordPress MCP",
  "server_url":      "https://wpmcp001.besca.app/mcp",
  "transport":       "streamable_http",
  "timeout_ms":      30000,
  "auth": { "type": "bearer", "bearer_token_ref": "mcp.wordpress-mcp.bearer_token" }
}
```

Put the actual key in the org's Vault under `mcp.wordpress-mcp.bearer_token`; L1 holds
only the reference. Then a tool step:

```json
{
  "id": "draft_page", "kind": "tool", "protocol": "mcp",
  "tool_ref": { "connection_id": "wordpress-mcp", "tool_name": "wp_content_create" },
  "inputs": {
    "site":  "@input.site_label",
    "type":  "page",
    "title": "@input.page_title",
    "content": "@compose_copy.output.html"
  }
}
```

Read the result downstream with OEL: `@draft_page.output.item.id`.

### 4.6 In BeX Ops (source connector)

```bash
POST /api/v1/bexo/config/source/connect
{ "source_type": "mcp", "url": "https://wpmcp001.besca.app/mcp" }
```

BeX runs `tools/list` and drafts one Capability per tool, typed from each
`inputSchema`.

### 4.7 Verify setup

```bash
curl -s https://wpmcp001.besca.app/health
```

```json
{
  "status": "ok",
  "server": "wordpress-mcp",
  "version": "1.0.0",
  "protocolVersion": "2025-06-18",
  "mode": "multi-tenant",
  "auth": "per-account-bearer",
  "register": "open",
  "ready": true,
  "tools": 20
}
```

Then one real call:

```bash
curl -s -X POST https://wpmcp001.besca.app/mcp \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer wp_YOUR_KEY' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call",
       "params":{"name":"wp_site_list","arguments":{}}}'
```

## 5. The agent workflow — how to drive it

The canonical task, designing and publishing a page:

```
  wp_site_list                     which sites can I act on?
        |
  wp_elementor_status              can this site take a designed layout?
        |
  wp_media_upload  (optional)      get image ids for the layout
        |
  wp_elementor_page_create         build the page      -> DRAFT, id returned
        |
  wp_elementor_get                 read the outline back and check it
        |
  wp_content_preview               links for a human to review
        |
  wp_content_publish               the only step that goes public
```

For ordinary posts, swap the two Elementor steps for `wp_content_create` and
`wp_content_update`.

### Golden rules

1. **`site` is required on every site-scoped tool.** Pass the label, the domain, or
   the `site_id`. Start with `wp_site_list` if you are unsure.
2. **Nothing you create is public.** Creation always yields a draft, and
   `wp_content_update` will reject a `status` argument outright. Publishing is only
   `wp_content_publish`.
3. **Check Elementor before designing.** `wp_elementor_status` tells you whether the
   plugin is active and new enough. Building against a site without it fails with
   `elementor_missing`.
4. **`wp_elementor_set` replaces the whole layout.** Read the current one with
   `wp_elementor_get` first if you mean to preserve part of it.
5. **Do not write HTML into an Elementor page.** `wp_content_update`'s `content` sets
   the classic fallback field, which Elementor does not render. Use the Elementor tools.
6. **Upload images before referencing them.** `wp_media_upload` returns an id; pass it
   as an image widget's `media_id` rather than hot-linking a `url`.
7. **Reach Pro widgets with `type: "raw"`.** Pass the Elementor `widgetType` and its
   `settings` and they go through untouched.
8. **Deletes trash by default.** `permanent: true` is irreversible; do not pass it
   unless the user asked for it in those terms.

## 6. Reading tool results

Every call returns both a JSON `structuredContent` object and a `text` copy of the
same JSON. Bind to `structuredContent`.

```json
{
  "content": [{ "type": "text", "text": "{ … }" }],
  "structuredContent": {
    "created": true,
    "item": { "id": 412, "type": "page", "title": "Autumn offer", "status": "draft" }
  }
}
```

In BeX/OEL: `@draft_page.output.item.id`.

A failed call sets `isError: true` and puts a stable reason in the same place:

```json
{
  "isError": true,
  "structuredContent": {
    "error": {
      "reason": "elementor_missing",
      "message": "Elementor is not installed on this site.",
      "hint": "Install and activate Elementor, then run wp_site_verify."
    }
  }
}
```

Branch on `error.reason`, never on the prose.

## 7. Error handling

| Situation | What you get | Agent should |
|---|---|---|
| Bad or missing API key | HTTP 401 | Stop. The key is wrong or revoked |
| Unknown tool name | JSON-RPC `-32601` | Fix the name against `tools/list` |
| Missing required argument | JSON-RPC `-32602` | Supply it and retry |
| `site` does not match anything | `isError`, `site_not_found` | Call `wp_site_list` and use a real one |
| Application Password revoked | `isError`, `auth_failed` | Ask the user to re-register the site |
| Credentials never reached PHP | `isError`, `auth_header_stripped` | Give the user the `.htaccess` fix in §3 |
| WordPress user lacks the capability | `isError`, `forbidden` | Re-register with an Administrator account |
| Post or page id does not exist | `isError`, `not_found` | Re-read with `wp_content_list` |
| Elementor absent or too old | `isError`, `elementor_missing` / `elementor_unsafe` | Report it; do not fall back to writing HTML |
| Layout accepted but not stored | `isError`, `upstream_error` with a hint | Report it — protected meta is blocked on that site |
| Site throttling | `isError`, `rate_limited` | Back off and retry once |
| Site unreachable | `isError`, `site_unreachable` | Report it; the site is down or blocking us |
| Host served a CAPTCHA | `isError`, `host_bot_challenge` | Hosting is blocking automated clients — see the troubleshooting row below |

## 8. Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Registration says the credentials were rejected | Login name, not display name or email. Keep the spaces in the password |
| Registration reports `auth_header_stripped` | Apache/CGI is dropping the header — add the `SetEnvIf` line from §3 |
| **Application Passwords** section missing in wp-admin | The site is not on HTTPS, or a security plugin disabled the feature |
| `rest_api_disabled` on a real WordPress site | A security plugin is blocking `/wp-json/`. Allow REST for authenticated users |
| `host_bot_challenge` — works from your laptop, fails from the server | The host is challenging datacenter IPs. On **SiteGround** this is Anti-Bot AI: ask support to exempt REST API traffic for the site, allowlisting the user agent `bex-wordpress-mcp/1.0` (more durable than IPs, since Workers egress from many addresses) |
| Registration refused with `invalid_site_url` | The URL is not HTTPS, or resolves to a private/internal address |
| `Too many registration attempts` | Per-IP limit, 20/hour by default. Wait an hour |
| Elementor page renders unstyled after a write | Elementor rebuilds its CSS on first view; reload once. If it persists, open and re-save it in the editor |
| Elementor tools say `elementor_unsafe` | Elementor is older than 4.0.5. Update it, then run `wp_site_verify` |
| Layout "not stored" error | A security plugin is filtering protected meta — see DOCUMENTATION.md |
| Lost the API key | It cannot be recovered. Re-register your sites, or ask an operator to mint a replacement token |

## Appendix — Tool quick reference

### Sites

| Tool | Purpose |
|---|---|
| `wp_site_register` | Add a WordPress site to this key. Validates the credentials live before storing |
| `wp_site_list` | Every site on this key, with its Elementor status. No credentials |
| `wp_site_verify` | Re-check stored credentials and refresh the site snapshot |
| `wp_site_remove` | Forget a site. Changes nothing on WordPress itself |

### Content

| Tool | Purpose |
|---|---|
| `wp_content_list` | List or search posts and pages, including drafts |
| `wp_content_get` | One item in full, with its raw content |
| `wp_content_create` | Create a post or page — always as a draft |
| `wp_content_update` | Change fields on an existing item. Cannot change status |
| `wp_content_delete` | Trash an item, or destroy it with `permanent: true` |

### Publishing

| Tool | Purpose |
|---|---|
| `wp_content_publish` | The only way to make content public. Also schedules and publishes privately |
| `wp_content_unpublish` | Return a published item to draft |
| `wp_content_preview` | Preview, editor and permalink URLs for reviewing a draft |

### Media

| Tool | Purpose |
|---|---|
| `wp_media_list` | Search the media library |
| `wp_media_upload` | Upload from a public HTTPS URL or base64 bytes; returns the attachment id |

### Taxonomy

| Tool | Purpose |
|---|---|
| `wp_taxonomy_list` | List categories or tags |
| `wp_taxonomy_create` | Create a category or tag |

### Elementor

| Tool | Purpose |
|---|---|
| `wp_elementor_status` | Whether this site can take a designed layout, and which version |
| `wp_elementor_get` | Read a page's layout as a structural outline |
| `wp_elementor_set` | Replace a page's layout. Verified by reading it back |
| `wp_elementor_page_create` | Create a new draft page and design it in one call |

**Page template.** `wp_content_create`, `wp_content_update` and `wp_elementor_page_create`
take an optional `template`: `elementor_header_footer` (Full Width — keeps the theme
header and footer but drops the sidebar and goes edge to edge), `elementor_canvas`
(blank — no header, footer or sidebar), or empty for the theme default. Use it to turn a
page into a proper landing page.
