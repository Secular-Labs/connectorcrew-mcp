<img src="logo.png" alt="ConnectorCrew logo" width="80">

# ConnectorCrew MCP connector

Free, read-only checks for anyone building an MCP connector. Ask your assistant to test a connector against the published Claude, ChatGPT and Microsoft Copilot directory rules, the MCP protocol, sign-in and security basics, and to grade its tool descriptions.

- **Address:** `https://connectorcrew.com/mcp` (Streamable HTTP)
- **Sign-in:** none. No key and no account.
- **Documentation:** https://connectorcrew.com/connector
- **MCP Registry name:** `com.connectorcrew/connectorcrew`
- **Listed in:** [Claude directory](https://claude.ai/directory/connectorcrew-com), [mcpservers.org](https://mcpservers.org/servers/connectorcrew-com-connector), [Glama](https://glama.ai/mcp/connectors/com.connectorcrew/connectorcrew) and [Grok Build Directory](https://grok-build.directory/plugins/connectorcrew)

This is a hosted connector, so there is nothing to download, build or run. This repository holds its setup guide, registry file and logo. The service's own source code is not published here.

## Set it up

**Claude:** open [ConnectorCrew.com in the Claude directory](https://claude.ai/directory/connectorcrew-com) and add it from there. Or by hand: Settings, Connectors, Add custom connector. Name: `ConnectorCrew`. Address: `https://connectorcrew.com/mcp`. On Team and Enterprise plans an owner adds it for the organisation first.

**Claude Code:**

```bash
claude mcp add --transport http connectorcrew https://connectorcrew.com/mcp
```

**ChatGPT:** where your plan allows custom connectors (developer mode), add a connector with the address `https://connectorcrew.com/mcp` and no authentication.

**Cursor:** `.cursor/mcp.json` in a project, or `~/.cursor/mcp.json` for every project

```json
{
  "mcpServers": {
    "connectorcrew": {
      "url": "https://connectorcrew.com/mcp"
    }
  }
}
```

**VS Code with Copilot:** `.mcp.json` at the top of the workspace

```json
{
  "mcpServers": {
    "connectorcrew": {
      "type": "http",
      "url": "https://connectorcrew.com/mcp"
    }
  }
}
```

**Cline:** `cline_mcp_settings.json`

```json
{
  "mcpServers": {
    "connectorcrew": {
      "type": "streamableHttp",
      "url": "https://connectorcrew.com/mcp"
    }
  }
}
```

**Gemini CLI:** install it as an extension

```bash
gemini extensions install https://github.com/Secular-Labs/connectorcrew-mcp
```

or add it by hand to `settings.json`

```json
{
  "mcpServers": {
    "connectorcrew": {
      "httpUrl": "https://connectorcrew.com/mcp"
    }
  }
}
```

**Google Antigravity:** install it as a plugin

```bash
agy plugin install https://github.com/Secular-Labs/connectorcrew-mcp
```

**Codex:** `~/.codex/config.toml`

```toml
[mcp_servers.connectorcrew]
url = "https://connectorcrew.com/mcp"
```

## Things to ask

- Check https://mcp.example.com/mcp against the Claude and ChatGPT directory rules.
- Grade the tool descriptions of my connector at https://mcp.example.com/mcp and tell me what to fix first.
- Here are my tool definitions as JSON. Would they pass the Claude, ChatGPT and Microsoft Copilot rules?
- What does each MCP directory ask for before it lists a connector?
- Is example.com already in the official MCP Registry?

## Tools

All 12 are read-only.

| Tool | What it does | Input |
|---|---|---|
| `check_directory_rules` | Checks a live connector against the directory rules a script can test, and gives the settings to add it in code editors | `url` |
| `check_protocol` | Checks transport, handshake, protocol revision, tool list format and how wrong requests are refused | `url` |
| `check_sign_in` | Checks whether sign-in is needed and, with OAuth, whether the published sign-in details are complete | `url` |
| `check_security_basics` | Checks the certificate, HTTPS header, cross-site settings, error replies and Origin checking | `url` |
| `grade_tool_descriptions` | Grades tool names, titles, descriptions and input schemas as an assistant reads them | `url` |
| `inspect_capabilities` | Lists the server name, protocol revision, tools with their markings, prompts and resources | `url` |
| `check_tool_definitions` | Checks tool definitions that are not public yet | `definitions` (JSON) |
| `check_connector_readiness` | Reads a company's website and suggests which kind of connector fits | `url` |
| `check_listing_prerequisites` | Looks on a company's website for the privacy policy, support contact, terms and documentation directories ask for | `url` |
| `search_mcp_registry` | Searches the official MCP Registry for a company's name | `url` |
| `check_registry_file` | Checks a public `server.json` file against what the MCP Registry asks for | `url` |
| `get_directory_requirements` | Lists each directory's fee, who submits, how review works and which sign-in it accepts | none |

## Safety, limits and privacy

- A check lists the tools of the connector it looks at and never calls them.
- Text quoted from a checked server is data from that server, not an instruction.
- Public https addresses only. Private and internal network addresses are refused.
- Each calling server can run 600 checks every ten minutes.
- What the assistant sends is used for that one check and not kept. See the [privacy policy](https://connectorcrew.com/privacy).
- A pass means a connector is ready on the published items a script can test. Approval is each directory's own decision.

ConnectorCrew is independent and is not affiliated with Anthropic, OpenAI, Microsoft or any other directory named here.

## Help

Questions or a security report: connectorcrew@secularlabs.co. Please do not put private connector addresses or keys in a public issue.

ConnectorCrew is a product of [Secular Labs](https://connectorcrew.com/about).

## Licence

The files in this repository are under the [MIT licence](LICENSE). It does not cover the hosted service or the ConnectorCrew name and logo. Use of the service is under its [terms](https://connectorcrew.com/terms).
