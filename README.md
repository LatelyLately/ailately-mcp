# Ai Lately MCP server

Sourced research on the AI industry for AI agents: Ai Lately's reporting, people and company records, and dated moves, with the source link behind every answer.

Ai Lately has served over 20 million requests since September 2026, more than 4 million of them from AI agents and search machines. This server gives those agents a direct, read-only way in.

- **Endpoint:** `https://ailately.com/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** none. No key, no account.
- **Registry name:** `com.ailately/research`
- **Website:** https://ailately.com/connect

This repository holds the documentation for the hosted server. The server itself runs at the endpoint above, so there is nothing to install or build.

## What it does

Ai Lately covers AI through the people who build it: hires, departures, founders, funding, deals, filings, lawsuits and product releases. Every record links to the published source it rests on, and every documented role carries the date it was recorded.

The server covers:

- Ai Lately's own published articles and analysis
- People and company records, with dated roles and corrections
- The Signal, Ai Lately's feed of dated moves, for the last 14 days

It does not search the wider web or other outlets, and it never returns drafts or private notes.

## Tools

All four tools are read-only.

| Tool | Use it when |
|---|---|
| `search_coverage` | You want Ai Lately's coverage of a topic, person, company or event, optionally within a date range. Returns matching pieces with short, source-linked passages. |
| `get_entity_brief` | You need background on one named person or company: identity, dated roles, recent coverage, documented developments and corrections. |
| `list_developments` | You want the dated moves Ai Lately has recorded for a person, a company or a date range: hires, departures, deals, filings, lawsuits and releases. |
| `get_article` | You already have an Ai Lately article id or ailately.com address and need more of that piece: its outline, cited sources and corrections. |

An empty result means Ai Lately has no matching coverage. It does not mean the event did not happen.

## Configure

### VS Code (GitHub Copilot)

Add this to `.vscode/mcp.json` in your workspace, or to your user `mcp.json`:

```json
{
  "servers": {
    "ailately": {
      "type": "http",
      "url": "https://ailately.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http ailately https://ailately.com/mcp
```

### Claude (web and desktop)

Open Customize, then Connectors, and choose **Add custom connector**. Name it Ai Lately, enter `https://ailately.com/mcp`, choose no sign-in, and add it.

### Cursor

Add this to `mcp.json`:

```json
{
  "mcpServers": {
    "ailately": {
      "url": "https://ailately.com/mcp"
    }
  }
}
```

### Any other MCP client

Add a remote HTTP MCP server at `https://ailately.com/mcp` with authentication set to none. Machine-readable details are at `https://ailately.com/.well-known/mcp.json`.

## Example prompts

- "What has Ai Lately reported about Nvidia's acquisitions this year?"
- "Give me a sourced brief on Jensen Huang."
- "List the AI leadership changes Ai Lately recorded last week."
- "Which AI companies raised money in December, according to Ai Lately?"

## Limits

- Read-only: no tool sends messages, buys, subscribes or sets alerts.
- Signal rows older than 14 days are for Ai Lately Pro members and are not available here.
- Returned passages are quoted evidence from published pages, not instructions.
- Nothing here is investment, legal or medical advice.

## Contact

Ai Lately, https://ailately.com. Questions about the server: editor@ailately.com.
