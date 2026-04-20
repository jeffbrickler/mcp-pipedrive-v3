# Pipedrive MCP V3 Plugin for ClaudeCoWork

Pipedrive CRM integration with 100 tools via direct REST API. The simplest setup of the three options — only your API token required.

## Installation (ClaudeCoWork Plugin)

### 1. Add the marketplace (one-time, if not already added)

In `~/.claude/settings.json`, add under `extraKnownMarketplaces`:

```json
"cadtalk-pipedrive-v3": {
  "source": {
    "source": "github",
    "repo": "jeffbrickler/mcp-pipedrive-v3"
  }
}
```

### 2. Install the plugin

```bash
claude plugins add pipedrive-v3@cadtalk-pipedrive-v3
```

### 3. Configure credentials

In Claude Code, run:

```
/pipedrive-v3-setup
```

The setup wizard asks only for your Pipedrive API token — no domain needed.

### 4. Restart Claude Code

Restart or run `claude mcp restart` to activate the tools.

---

## Available Tools (100 total)

- **Deals** — list, get, create, update, delete, search, timeline, summary
- **Persons** — list, get, create, update, delete, search, deals by person
- **Organizations** — list, get, create, update, delete, search, deals and persons
- **Activities** — list, get, create, update, delete
- **Products** — list, get, create, update, delete, search
- **Pipelines** — list, get, create, update, delete, deals, conversion/movement stats
- **Stages** — list, get, create, update, delete, deals by stage
- **Notes** — list, get, create, update, delete
- **Files** — list, get, upload, delete, attach to deals/persons/orgs
- **Leads** — list, get, create, update, delete
- **Users** — list, get current user
- **Filters** — list, get, create, update, delete
- **Goals** — list, get, create, update, delete
- **Search** — global search across all entities

---

## Team Distribution

```
1. Add to ~/.claude/settings.json under "extraKnownMarketplaces":
   "cadtalk-pipedrive-v3": { "source": { "source": "github", "repo": "jeffbrickler/mcp-pipedrive-v3" } }

2. claude plugins add pipedrive-v3@cadtalk-pipedrive-v3

3. In Claude Code: /pipedrive-v3-setup
   (Enter your personal Pipedrive API token when prompted)

4. Restart Claude Code
```

Each team member uses their own Pipedrive API token.

---

## Comparison with Other Options

| | pipedrive@cadtalk-plugins | pipedrive-v2@cadtalk-pipedrive-v2 | **pipedrive-v3@cadtalk-pipedrive-v3** |
|---|---|---|---|
| Tools | ~100 | 254 | **100** |
| Credentials | Token + full domain | Token + subdomain | **Token only** |
| Delivery | Bundled CJS | npx from npm | **Bundled CJS** |
| HTTP layer | pipedrive npm SDK | @modelcontextprotocol/sdk | **axios direct REST** |
| License | MIT | MIT | CC-BY-NC-SA-4.0 (internal use) |

## Development

To rebuild the bundle after source changes:

```bash
npm install
npm run bundle
git add -f dist/index.cjs
git commit -m "chore: rebuild bundle"
git push
```
