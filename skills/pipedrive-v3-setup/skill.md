---
name: pipedrive-v3-setup
description: First-run setup for the Pipedrive V3 MCP plugin (100 tools, direct REST API). Prompts for API token and writes the MCP server configuration to Claude Code settings.
---

# Pipedrive V3 Setup

You are configuring the Pipedrive V3 MCP server for this user. Follow these steps exactly.

## Step 1: Gather credentials

Ask the user for their **Pipedrive API Token** — found at:
Pipedrive → Settings → Personal preferences → API → Your personal API token

This is the only credential needed. Do not proceed until you have it.

## Step 2: Find the plugin install path

Run this Bash command to find where the plugin is installed:

```bash
find "$HOME/.claude/plugins/cache" -name "index.cjs" -path "*/pipedrive-v3*/dist/index.cjs" 2>/dev/null | head -1
```

If nothing is found, tell the user: "I couldn't locate the Pipedrive V3 plugin bundle. Please ensure the plugin was installed with `claude plugins add pipedrive-v3@cadtalk-pipedrive-v3`. The expected path is `~/.claude/plugins/cache/cadtalk-pipedrive-v3/pipedrive-v3/<version>/dist/index.cjs`."

## Step 3: Read the current settings.json

Read the file at `~/.claude/settings.json` to get the current contents. You will add to it without removing any existing entries.

## Step 4: Write the MCP server configuration

Add the `pipedrive-v3` entry under `mcpServers` in `~/.claude/settings.json`. The `command` must be `node`, the first arg must be the absolute path found in Step 2, and the `env` block must contain the literal API token the user provided.

The resulting `mcpServers` block should look like:

```json
"mcpServers": {
  "pipedrive-v3": {
    "command": "node",
    "args": ["/absolute/path/to/dist/index.cjs"],
    "env": {
      "PIPEDRIVE_API_TOKEN": "<token-from-user>"
    }
  }
}
```

If `mcpServers` already exists in settings.json, merge the `pipedrive-v3` entry into it without removing others. If it doesn't exist, add the key.

## Step 5: Confirm success

Tell the user:

> **Pipedrive V3 MCP configured!** Restart Claude Code (or run `claude mcp restart`) for the tools to become available.
>
> This server provides 100 Pipedrive tools covering deals, persons, organizations, activities, products, pipelines, stages, notes, files, leads, and more.
>
> Only your API token is needed — no domain configuration required.
>
> If you need to update your credentials later, run `/pipedrive-v3-setup` again.
