# Cursor

Cursor connects to the hosted server directly over Streamable HTTP. You sign in with your PacketExchange account, so there is nothing to install and no key to paste. The site has the same steps and a one-click **Add to Cursor** button at [packetexchange.io/mcp/cursor](https://packetexchange.io/mcp/cursor).

## Before you start

- No account is needed for the public tools. Account tools need a PacketExchange account with prepaid credit. Read [security.md](../security.md) first.

## Steps

1. Use **Add to Cursor** on [packetexchange.io/mcp/cursor](https://packetexchange.io/mcp/cursor), or add the server to `~/.cursor/mcp.json` yourself ([configs/cursor.json](../../configs/cursor.json)).

   ```json
   {
     "mcpServers": {
       "packetexchange": {
         "url": "https://packetexchange.io/mcp/connect"
       }
     }
   }
   ```

   If the file already lists other servers, add only the `"packetexchange": { ... }` entry inside the existing `mcpServers` object.
2. Open the MCP servers settings and check that `packetexchange` is turned on.
3. When it first connects, your browser opens the PacketExchange sign-in. Pick the permissions and allow.
4. Ask the agent. It calls the PacketExchange tools when your request needs them.

## Using an API key instead

Cursor can send an API key instead of signing in. Create a key at [packetexchange.io/dashboard/api-keys](https://packetexchange.io/dashboard/api-keys), set `PACKETEXCHANGE_API_KEY` in the environment Cursor starts from, for example in your shell profile, then start Cursor from that shell.

```sh
export PACKETEXCHANGE_API_KEY="your-api-key"
```

Then use this entry in `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "packetexchange": {
      "url": "https://packetexchange.io/mcp/http",
      "headers": {
        "Authorization": "Bearer ${env:PACKETEXCHANGE_API_KEY}"
      }
    }
  }
}
```

Cursor reads `${env:PACKETEXCHANGE_API_KEY}` from the environment it was started in, so the key never sits in the file.

## Check it works

In the agent chat, ask:

> List the three cheapest voice routes to the United Kingdom on PacketExchange.

## Troubleshooting

- **No tools are listed.** Turn the server off and on again in the MCP servers settings, and check the MCP output panel for errors.
- **A tool is refused for a missing permission.** Disconnect the app at [connected apps](https://packetexchange.io/dashboard/settings/connected-apps), then connect again and allow the permission. [tools.md](../tools.md) lists the permission for each tool.
- **A send is refused by a spend limit.** The error says which limit. See [spend limits](../security.md#spend-limits).
- **With an API key, account tools say the key is missing.** Cursor did not see the variable. Start Cursor from a terminal where `echo $PACKETEXCHANGE_API_KEY` prints your key. A 401 or 403 means the key is invalid, or lacks the scope the tool needs.
