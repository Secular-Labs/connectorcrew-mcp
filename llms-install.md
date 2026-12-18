# Install ConnectorCrew (guide for AI agents)

ConnectorCrew is a hosted MCP server. There is nothing to clone, build or run, and no key, account or environment variable is needed.

## Cline

1. Open `cline_mcp_settings.json` (Cline: MCP Servers, Configure).
2. Add this entry inside the existing `mcpServers` object. Keep every other entry as it is.

```json
"connectorcrew": {
  "type": "streamableHttp",
  "url": "https://connectorcrew.com/mcp"
}
```

3. Save the file. Cline connects by itself.

Use `"type": "streamableHttp"` exactly. Without it, the older SSE transport may be tried, which this server does not offer.

## Check that it works

1. The server shows 12 tools, for example `check_directory_rules` and `get_directory_requirements`.
2. Call `get_directory_requirements` with no arguments. It returns a list of directories with their fees and review steps.

## If it does not connect

- The address must be exactly `https://connectorcrew.com/mcp`, with https and no trailing slash.
- Do not add an API key or an authorization header.
- The network must allow outgoing https to connectorcrew.com.

Settings for other apps are in [README.md](README.md).
