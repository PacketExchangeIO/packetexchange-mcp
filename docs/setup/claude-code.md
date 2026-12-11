# Claude Code

Claude Code connects to the hosted server directly over Streamable HTTP. You sign in with your PacketExchange account, so there is nothing to install and no key to paste. The same steps are on the site at [packetexchange.io/mcp/claude](https://packetexchange.io/mcp/claude).

## Before you start

- No account is needed for the public tools. Account tools need a PacketExchange account with prepaid credit. Read [security.md](../security.md) first.

## Add it from the command line

1. Add the server.

   ```sh
   claude mcp add --transport http packetexchange https://packetexchange.io/mcp/connect
   ```

2. Start Claude Code, run `/mcp`, choose `packetexchange` and authenticate.
3. Your browser opens the PacketExchange sign-in. Pick the permissions, allow, and go back to the terminal.

Add `--scope user` to the first command to make the server available in every project.

## Or add it to the project configuration

Add a `.mcp.json` file to the project root ([configs/claude-code.json](../../configs/claude-code.json)).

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

The file contains no credentials and can be committed. Each person who uses the project signs in with their own PacketExchange account through `/mcp`. Claude Code asks you to approve project servers the first time it sees them.

## Using an API key instead

Claude Code can send an API key instead of signing in, for scripts and servers. Create a key at [packetexchange.io/dashboard/api-keys](https://packetexchange.io/dashboard/api-keys) and put it in an environment variable, for example in your shell profile.

```sh
export PACKETEXCHANGE_API_KEY="your-api-key"
```

Then use this `.mcp.json`.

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

Claude Code expands `${PACKETEXCHANGE_API_KEY}` from your shell, so the key never sits in the file.

## Check it works

Run `claude mcp list` and check that `packetexchange` is connected, or type `/mcp` in a session. Then ask:

> Give me a summary of the PacketExchange marketplace right now.

## Troubleshooting

- **Account tools ask you to sign in.** Run `/mcp`, choose `packetexchange` and authenticate again.
- **A tool is refused for a missing permission.** Disconnect the app at [connected apps](https://packetexchange.io/dashboard/settings/connected-apps), then authenticate again and allow the permission. [tools.md](../tools.md) lists the permission for each tool.
- **A send is refused by a spend limit.** The error says which limit. See [spend limits](../security.md#spend-limits).
- **With an API key, account tools say the key is missing.** Check that `PACKETEXCHANGE_API_KEY` is set in the shell that started Claude Code (`echo $PACKETEXCHANGE_API_KEY`), then restart the session. A 401 means the key is wrong, expired or revoked, and a 403 means it lacks the scope the tool needs.
