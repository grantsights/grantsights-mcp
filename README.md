# GrantSights MCP server

GrantSights finds US grants and private foundations for nonprofits, local governments, schools, researchers and
small businesses. This remote MCP server lets an AI assistant search open federal, state, foundation and corporate
grants with their deadlines and official sources, check one grant against an organization's facts, and rank the
private foundations most likely to fund a nonprofit from their IRS 990-PF filings.

- **Server URL:** `https://mcp.grantsights.com/mcp` (streamable HTTP)
- **Registry name:** `com.grantsights/grantsights` in the [official MCP Registry](https://registry.modelcontextprotocol.io)
- **Sign-in:** none. No account, API key or sign-in is needed.

This repository holds the server's public description, setup notes and plugin files. The server runs at
grantsights.com; there is no code to install.

## Tools

These eight read-only tools need no sign-in.

| Tool | What it does |
| --- | --- |
| `search_grants` | Finds grants someone could apply for, by need, cause, place, program name, notice number or Assistance Listing number. Covers open calls, standing programs and forecasts, each with its official source and what each date means. |
| `get_grant` | Reads one grant in full: who can apply, how much it gives, its application dates and rules, with quoted eligibility evidence. |
| `open_grant_review` | Reads one grant and, in apps that show it, opens a blank fit form, when the organization hasn't been described yet. |
| `assess_grant_fit` | Checks one grant against an organization's facts (type, state, what the money is for) and answers apply, review, watch or skip, with reasons, blockers, missing facts and quoted eligibility evidence. It doesn't estimate the odds of an award. |
| `find_organization` | Finds a US nonprofit's EIN by name or EIN in a state, from the IRS exempt organizations file. |
| `find_funders` | Ranks the private foundations most likely to fund a US nonprofit, from their 990-PF giving, with whether each takes requests. |
| `get_funder` | One private foundation's public summary from its 990-PF filings: whether it takes requests, how much it gives and what it funded recently. |
| `funders_of_organization` | The private foundations whose 990-PF grants went to a US nonprofit, largest total first. |

A past grant shows what a foundation funded, not that it's open now or that an organization is eligible. Check each
grant's official source before applying.

The server also lists `send_feedback`, which records what someone says about a result (it helped, wasn't a fit, or
had a wrong fact). Its account tools (`my_account`, `my_matches`, `my_tracker`, `my_week`, `save_match`,
`save_to_tracker`, `update_tracker`, `add_task`) work only for people who sign in with a GrantSights grant finder
account, and read or change only that account's saved list.

## Install as a plugin

This repository is also a plugin: the server plus a `grant-research` skill that tells the assistant which tool to
use and how to answer (official sources first, what each date means, no award odds).

**Claude Code:**

```sh
/plugin marketplace add grantsights/grantsights-mcp
/plugin install grantsights@grantsights
```

**Perplexity:** open Plugins, choose Import plugin from GitHub and paste `https://github.com/grantsights/grantsights-mcp`.

## Set up the server only

**VS Code (GitHub Copilot):** add to `.vscode/mcp.json`:

```json
{ "servers": { "grantsights": { "type": "http", "url": "https://mcp.grantsights.com/mcp" } } }
```

**Claude Code:**

```sh
claude mcp add --transport http grantsights https://mcp.grantsights.com/mcp
```

**Codex:**

```sh
codex mcp add grantsights --url https://mcp.grantsights.com/mcp
```

**Cursor:** add to `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` for every project:

```json
{ "mcpServers": { "grantsights": { "url": "https://mcp.grantsights.com/mcp" } } }
```

**Claude** (web, desktop and mobile): open Customize, then Connectors, choose Add custom connector, name it
GrantSights and enter `https://mcp.grantsights.com/mcp`.

**ChatGPT:** install GrantSights from the ChatGPT app directory.

Setup guide for every app: https://grantsights.com/connectors

## Use

Ask in plain words, for example:

- "Find open grants for a food pantry in Ohio, with sources."
- "Which private foundations are most likely to fund a youth literacy nonprofit in Texas?"
- "What grants can a city in Iowa use for water infrastructure?"
- "Find open SBIR Phase I funding for a small business, with deadlines."

## Data

GrantSights reads public records: federal and state grant notices, foundation and corporate calls, and foundations'
IRS 990-PF filings, each with its official source and, where recorded, when it was last checked. A question sends only the words of
the question and any organization facts you share to GrantSights. Privacy policy: https://grantsights.com/privacy.
Terms: https://grantsights.com/terms. Developer reference: https://grantsights.com/developers

## Support

team@grantsights.com
