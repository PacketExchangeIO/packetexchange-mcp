# VS Code

VS Code connects to the hosted server directly over Streamable HTTP, and GitHub Copilot uses its tools in agent mode. You sign in with your PacketExchange account, so no key goes in your files. The same steps are on the site at [packetexchange.io/mcp/vscode](https://packetexchange.io/mcp/vscode). For Microsoft 365 Copilot agents built in Copilot Studio, see [packetexchange.io/mcp/copilot](https://packetexchange.io/mcp/copilot).

## Before you start

- Use VS Code with GitHub Copilot. On Copilot Business and Enterprise, your organisation's admin decides whether MCP servers are allowed.
- No account is needed for the public tools. Account tools need a PacketExchange account with prepaid credit. Read [security.md](../security.md) first.

## Steps

1. [Add to VS Code](https://vscode.dev/redirect?url=vscode%3Amcp%2Finstall%3F%257B%2522name%2522%253A%2522packetexchange%2522%252C%2522type%2522%253A%2522http%2522%252C%2522url%2522%253A%2522https%253A%252F%252Fpacketexchange.io%252Fmcp%252Fconnect%2522%257D). VS Code shows the server so you can check it before you install.
2. Or run **MCP: Add Server** from the Command Palette, choose **HTTP**, paste `https://packetexchange.io/mcp/connect` and name it `packetexchange`.
3. Trust the server when VS Code asks. Your browser opens the PacketExchange sign-in. Pick the permissions and allow.
4. Open Copilot Chat in agent mode and ask. The PacketExchange tools appear in its tools list.

To keep the server with a workspace, add `.mcp.json` to the workspace ([configs/vscode.json](../../configs/vscode.json)).

```json
{
  "mcpServers": {
    "packetexchange": {
      "type": "http",
      "url": "https://packetexchange.io/mcp/connect"
    }
  }
}
```

## Using an API key instead

VS Code can send an API key instead of signing in. Create a key at [packetexchange.io/dashboard/api-keys](https://packetexchange.io/dashboard/api-keys) and set it in the `PACKETEXCHANGE_API_KEY` environment variable. Then use this `.mcp.json` in your workspace.

```json
{
  "mcpServers": {
    "packetexchange": {
      "type": "http",
      "url": "https://packetexchange.io/mcp/http",
      "headers": {
        "Authorization": "Bearer ${PACKETEXCHANGE_API_KEY}"
      }
    }
  }
}
```

VS Code reads the key from the environment variable, so the key never sits in the file.

## Check it works

In agent mode, ask:

> Show me details for the cheapest voice route to Nigeria on PacketExchange.

## Troubleshooting

- **The server does not start.** Run **MCP: List Servers** from the Command Palette, select `packetexchange` and choose **Show Output**.
- **A tool is refused for a missing permission.** Disconnect the app at [connected apps](https://packetexchange.io/dashboard/settings/connected-apps), then connect again and allow the permission. [tools.md](../tools.md) lists the permission for each tool.
- **A send is refused by a spend limit.** The error says which limit. See [spend limits](../security.md#spend-limits).
- **With an API key, a tool fails with 401 or 403.** The key is invalid, or lacks the scope the tool needs.
