# Petrosoft MCP — Claude plugin

Connects Claude to Petrosoft MCP Hub (CStoreOffice data) and teaches it
which Petrosoft MCP server fits each task.

## What is inside

- **Connectors** (`.mcp.json`), signed in with your Petrosoft account:
  - `petrosoft-account` — company profile, business units (stations),
    groups, operating hours;
  - `petrosoft-sales-and-margins` — sales, margins, tenders, dayparts,
    cashier performance, refunds and voids;
  - `petrosoft-feedback` — report a problem, suggest a feature, vote.
- **Skill** `petrosoft-mcp` (`skills/petrosoft-mcp/`):
  - `SKILL.md` — how to pick a server, token budget, safe working rules,
    feedback and release notes;
  - `servers.md` — catalog of every Petrosoft MCP server and when to
    choose it;
  - `scenarios.md` — typical business questions.

Only three servers are connected by default: every connected server
adds its tool list to each request. Add specialized servers from the
catalog when a task needs them — see https://mcp-landing.petrosoft.cloud.

## Install

Claude (web, Desktop, Cowork): Customize → Plugins → Add → Add
marketplace, paste `https://github.com/Petrosoft-LLC/petrosoft-mcp-plugin`, then install `petrosoft-mcp`.

Claude Code:

```bash
claude plugin marketplace add https://github.com/Petrosoft-LLC/petrosoft-mcp-plugin
claude plugin install petrosoft-mcp@petrosoft
```

Then sign in with your Petrosoft account when a connector asks for it.

### No rights to install?

In a Team or Enterprise organization, plugins may be managed by an
administrator. If you see no **Add** button or cannot install the
plugin, contact the administrator of your Claude organization and ask
them to:

1. open Organization settings → Plugins;
2. click **Add** and add this repository as a marketplace;
3. make `petrosoft-mcp` available to install (or installed by default).

## License

Proprietary, see [LICENSE](LICENSE). Copyright (c) 2026, Petrosoft LLC.
