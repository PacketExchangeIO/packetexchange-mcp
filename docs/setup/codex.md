# Codex

The Codex CLI, the IDE extension and the ChatGPT desktop app share the same set-up, so you add PacketExchange once. You sign in with your PacketExchange account, so there is no key to paste. The same steps are on the site at [packetexchange.io/mcp/codex](https://packetexchange.io/mcp/codex).

## Before you start

- No account is needed for the public tools. Account tools need a PacketExchange account with prepaid credit. Read [security.md](../security.md) first.

## Codex CLI

1. Add the server and sign in.

   ```sh
   codex mcp add packetexchange --url https://packetexchange.io/mcp/connect
   codex mcp login packetexchange
   ```

2. Your browser opens the PacketExchange sign-in. Pick the permissions and allow.
3. Start Codex and run `/mcp` to check that `packetexchange` is connected.

The first command writes this to `~/.codex/config.toml` ([configs/codex.toml](../../configs/codex.toml)), so you can also add it by hand and then run `codex mcp login packetexchange`.

```toml
[mcp_servers.packetexchange]
url = "https://packetexchange.io/mcp/connect"
```

## The ChatGPT desktop app and the IDE extension

They read the same settings as the CLI, so a server added there is already here.

1. Open **Settings** in the desktop app, or the gear menu in the IDE extension, then **MCP servers**.
2. Choose **Add server**, name it `packetexchange`, choose **Streamable HTTP** and paste `https://packetexchange.io/mcp/connect`.
3. Save and restart. Choose **Authenticate** next to `packetexchange`, then sign in to PacketExchange and allow.

## Using an API key instead

Codex can send an API key instead of signing in. Create a key at [packetexchange.io/dashboard/api-keys](https://packetexchange.io/dashboard/api-keys) and set it in the environment Codex starts from, for example in your shell profile.

```sh
export PACKETEXCHANGE_API_KEY="your-api-key"
```

Then use this in `~/.codex/config.toml`.

```toml
[mcp_servers.packetexchange]
url = "https://packetexchange.io/mcp/http"
bearer_token_env_var = "PACKETEXCHANGE_API_KEY"
```

Codex sends the value of `PACKETEXCHANGE_API_KEY` as the bearer token each time it connects. The configuration file stores only the variable's name.

## Check it works

Run `codex mcp list` and check that `packetexchange` is listed, or type `/mcp` in a session. Then ask:

> Give me a summary of the PacketExchange marketplace right now.

## Troubleshooting

- **Account tools ask you to sign in.** Run `codex mcp login packetexchange` again.
- **A tool is refused for a missing permission.** Disconnect the app at [connected apps](https://packetexchange.io/dashboard/settings/connected-apps), then sign in again and allow the permission. [tools.md](../tools.md) lists the permission for each tool.
- **A send is refused by a spend limit.** The error says which limit. See [spend limits](../security.md#spend-limits).
- **The server does not connect.** Update Codex to a current release.
- **With an API key, account tools say the key is missing.** Check that `PACKETEXCHANGE_API_KEY` is set in the shell that started Codex, then start a new session. A 401 or 403 means the key is invalid, or lacks the scope the tool needs.
