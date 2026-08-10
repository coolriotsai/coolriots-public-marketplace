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
