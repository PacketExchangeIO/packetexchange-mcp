# Claude on the web and desktop

Add PacketExchange to Claude as a custom connector, on the web or in the Claude desktop app. You sign in with your PacketExchange account and choose what Claude may do. There is nothing to install and no key to paste. The same steps are on the site at [packetexchange.io/mcp/claude](https://packetexchange.io/mcp/claude).

## Before you start

- Custom connectors work on the Free, Pro, Max and Ultra plans. The Free plan allows one custom connector.
- No account is needed for the public tools. Account tools need a PacketExchange account with prepaid credit. Read [security.md](../security.md) first.

The address to add is:

```text
https://packetexchange.io/mcp/connect
```

## Steps

[Add to Claude](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=PacketExchange&connectorUrl=https%3A%2F%2Fpacketexchange.io%2Fmcp%2Fconnect) opens Claude with the name and address filled in, for you to check and confirm. Or add it yourself.

1. In Claude, open **Customize**, then **Connectors**.
2. Choose **Add**, then **Add custom connector**.
3. Paste the address above, name it PacketExchange and continue.
4. Keep the sign-in settings Claude detects and choose **Add**.
5. Choose **Connect**. Sign in to PacketExchange, pick the permissions and allow.
6. In a chat, open the **+** menu, then **Connectors**, and turn PacketExchange on.

## Claude Team and Enterprise

An Owner adds the connector once for the organisation. Members then connect with their own PacketExchange account.

1. An Owner opens organisation settings, then **Connectors**, adds a custom connector with the address above and chooses **Add**. [Add for your organisation](https://claude.ai/admin-settings/connectors?modal=add-custom-connector&connectorName=PacketExchange&connectorUrl=https%3A%2F%2Fpacketexchange.io%2Fmcp%2Fconnect) opens organisation settings with the details filled in.
2. Each member opens **Customize**, then **Connectors**, finds PacketExchange marked as custom and chooses **Connect**.
3. Sign in to PacketExchange when asked, pick the permissions and allow.

The Claude mobile apps use connectors added on the web or in the desktop app, so add PacketExchange there first.

## Using an API key instead

Claude Desktop can also start the server from its configuration file through the [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) bridge, sending an API key as a header. This needs a current Node.js LTS release, so that `npx` is available.

1. Create a key at [packetexchange.io/dashboard/api-keys](https://packetexchange.io/dashboard/api-keys).
2. Open **Settings**, then **Developer**, and choose **Edit Config**. This opens `claude_desktop_config.json`.
   - macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
   - Windows: `%APPDATA%\Claude\claude_desktop_config.json`
3. Add the `packetexchange` entry to `mcpServers`. If the file is empty, use exactly this ([configs/claude-desktop.json](../../configs/claude-desktop.json)).

   ```json
   {
     "mcpServers": {
       "packetexchange": {
         "command": "npx",
         "args": [
           "-y",
           "mcp-remote",
           "https://packetexchange.io/mcp/http",
           "--transport",
           "http-only",
           "--header",
           "Authorization:${PACKETEXCHANGE_AUTH_HEADER}"
         ],
         "env": {
           "PACKETEXCHANGE_AUTH_HEADER": "Bearer YOUR_API_KEY"
         }
       }
     }
   }
   ```

   If the file already lists other servers, add only the `"packetexchange": { ... }` entry inside the existing `mcpServers` object.
4. Replace `YOUR_API_KEY` with your key, keeping the word `Bearer` and the space before it.
5. Save the file and restart Claude Desktop completely.

The header value is passed through the `env` block, rather than written into `args`, because an argument that contains a space can be split on some platforms. `mcp-remote` substitutes `${PACKETEXCHANGE_AUTH_HEADER}` itself.

This file then holds your API key. Keep it private. Do not share it, commit it or paste it into a chat.

## Check it works

Open a new chat with PacketExchange turned on. Then ask:

> What is my PacketExchange balance?

## Troubleshooting

- **Account tools ask you to sign in.** Open **Customize**, then **Connectors**, and choose **Connect** next to PacketExchange.
- **A tool is refused for a missing permission.** Disconnect the app at [connected apps](https://packetexchange.io/dashboard/settings/connected-apps), then connect again and allow the permission. [tools.md](../tools.md) lists the permission for each tool.
- **A send is refused by a spend limit.** The error says which limit. See [spend limits](../security.md#spend-limits).
- **With an API key, the server does not start.** Run `npx -y mcp-remote https://packetexchange.io/mcp/http --transport http-only` in a terminal to see the error. The most common cause is that Node.js is missing or too old. Claude Desktop writes MCP logs to `~/Library/Logs/Claude/` on macOS and `%APPDATA%\Claude\logs\` on Windows.
