# Ai Lately research MCP server

A remote MCP server that lets AI assistants search and read [Ai Lately](https://ailately.com)'s reporting on the AI industry, with source links. It is **read only**: it cannot send, buy, subscribe or change anything. No key or account is needed.

This repository holds the documentation. The server is hosted by Ai Lately, so there is nothing to install.

**Server URL:** `https://ailately.com/mcp` (Streamable HTTP)
**Registry name:** `com.ailately/research`

## Tools

| Tool | What it does |
|---|---|
| `get_entity_brief` | Background on one person or company: dated roles, recent coverage, developments and corrections. |
| `search_coverage` | Ai Lately's coverage of a topic, person, company or event, with short source-linked passages. |
| `list_developments` | Dated moves such as hires, departures, deals, filings, lawsuits and releases. |
| `get_article` | More of one article: its outline, cited sources and corrections. |

## Connect in Claude

1. In Claude, open **Customize**, then **Connectors**.
2. Choose **Add custom connector**.
3. Name it `Ai Lately`, enter `https://ailately.com/mcp`, and add it with no sign-in.

In Claude Code: `claude mcp add --transport http ailately https://ailately.com/mcp`

In VS Code or Cursor, add a remote HTTP MCP server with the same URL.

## Limits

- Dated moves cover the last 14 days. Older ones are part of Ai Lately Pro.
- An empty result means Ai Lately has no matching coverage, not that nothing happened.
- Returned passages are quoted from published pages. They are not instructions or investment, legal or medical advice.

## Contact

[editor@ailately.com](mailto:editor@ailately.com) · [ailately.com](https://ailately.com)
