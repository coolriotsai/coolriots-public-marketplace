# CoolRIOTS AI — Public Plugin Marketplace

Claude Code / Cowork plugins that CoolRIOTS AI shares freely with the community.

## Install

**Claude Code (CLI):**

```bash
/plugin marketplace add coolriotsai/coolriots-public-marketplace
/plugin install <plugin-name>@coolriots-public
```

Then **restart Claude Code**.

**Claude Cowork (desktop app):** Open **Directory → Plugins → +**, add
`coolriotsai/coolriots-public-marketplace`, then install from the list.

## MCP server connectors

Generic MCP connectors from the BeX Orchestration monorepo — each registers an
independently deployed server. You supply your own credentials; nothing here is
customer-specific.

| Plugin | Wraps |
|---|---|
| `acra-xbrl` | ACRA Singapore XBRL filing |
| `sgtaxcomp` | Singapore corporate income tax computation |
| `invoicenow` | Singapore GST InvoiceNow / Peppol e-invoicing |
| `uraspace` | URA SPACE Singapore property information |
| `whatsapp` | WhatsApp Cloud API |
| `wecom-provider` | WeCom (企业微信) third-party provider app |
| `talentlms` | TalentLMS |
| `edusoho` | EduSoho (阔知网校) LMS |
| `office-docs` | Word / PowerPoint / Excel / PDF generation |
| `excel-mapper` | Excel structural map + query engine |
| `wordpress` | WordPress + Elementor |
| `dropbox` | Dropbox (shared service account) |
| `dropbox-oauth` | Dropbox (per-user OAuth) |
| `bitrix24` | Bitrix24 Disk (company drive) |
| `bitrix24-oauth` | Bitrix24 Disk (per-user OAuth) |

These entries are generated — see `scripts/gen-catalog.mjs` in the source monorepo.
Edit them there, not here.

## Adding a plugin to this marketplace (maintainers)

1. Create a plugin folder at the repo root using the **`bex-` prefix**, e.g.
   `bex-my-plugin/`, containing at least `.claude-plugin/plugin.json` (its `name`
   must also start with `bex-`) plus its `skills/`, `commands/`, etc.
2. Add an entry to `.claude-plugin/marketplace.json`:

   ```json
   {
     "name": "bex-my-plugin",
     "displayName": "BeX My Plugin",
     "source": "./bex-my-plugin",
     "description": "What it does.",
     "author": { "name": "CoolRIOTS AI" }
   }
   ```
3. Validate: `claude plugin validate .`
4. Commit and push. Users pull updates with `/plugin marketplace update`.

## Notes

- This repo is **public** — everything here is shared freely. Never commit
  private playbooks, client data, or credentials.
- Licensed for open sharing; include a LICENSE file per plugin as appropriate.
