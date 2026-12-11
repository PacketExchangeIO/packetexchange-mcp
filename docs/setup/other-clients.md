# Other MCP clients

The server works with any client that supports the Streamable HTTP transport, or that can start a local command.

## AI apps with a guide on the site

These apps add PacketExchange in their own settings, with no configuration file. Each guide walks through the steps.

| App | Guide |
| --- | --- |
| ChatGPT | [packetexchange.io/mcp/chatgpt](https://packetexchange.io/mcp/chatgpt) |
| Copilot | [packetexchange.io/mcp/copilot](https://packetexchange.io/mcp/copilot) |
| Gemini and Antigravity CLI | [packetexchange.io/mcp/gemini](https://packetexchange.io/mcp/gemini) |
| Perplexity | [packetexchange.io/mcp/perplexity](https://packetexchange.io/mcp/perplexity) |
| Mistral Vibe | [packetexchange.io/mcp/mistral](https://packetexchange.io/mcp/mistral) |
| Grok | [packetexchange.io/mcp/grok](https://packetexchange.io/mcp/grok) |

Each guide is also available as Markdown by adding `.md` to its address.

## Streamable HTTP with sign-in (recommended)

Point the client at:

```text
https://packetexchange.io/mcp/connect
```

The client finds the PacketExchange sign-in (OAuth 2.1) by itself and opens a browser. Sign in with your PacketExchange account, pick the permissions and allow. Nothing goes in the configuration apart from the address.

## Streamable HTTP with an API key

Scripts and servers that cannot sign in point the client at:

```text
https://packetexchange.io/mcp/http
```

and send this header on every request:

```text
Authorization: Bearer <your API key>
```

Create the key at [packetexchange.io/dashboard/api-keys](https://packetexchange.io/dashboard/api-keys). Read it from an environment variable or your client's secret store rather than writing it into a configuration file. Without the header, the three public tools still work.

The server is stateless. Each JSON-RPC request is a `POST` answered with a JSON body, there is no session id, and any request may follow any other.

## Clients that start local commands

Use [`mcp-remote`](https://www.npmjs.com/package/mcp-remote) as a bridge, with an API key ([configs/generic-stdio.json](../../configs/generic-stdio.json)).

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

Replace `YOUR_API_KEY` with your key. The bridge needs a current Node.js LTS release. If your client uses a different file format, run the same command with `PACKETEXCHANGE_AUTH_HEADER` set in its environment.

```sh
PACKETEXCHANGE_AUTH_HEADER="Bearer $PACKETEXCHANGE_API_KEY" \
  npx -y mcp-remote https://packetexchange.io/mcp/http --transport http-only \
  --header 'Authorization:${PACKETEXCHANGE_AUTH_HEADER}'
```

## Agent frameworks

Frameworks with an MCP client take the same address, and the header when they use an API key. Register the server once at startup and let the framework list the tools with `tools/list`. Do not hard-code the tool list, as tools may be added.

## Check it works

Call `px_market_summary` with no arguments. It is free and returns marketplace totals. Then call `px_get_balance` to confirm the connection reaches your account.

Before calling any other tool, read [security.md](../security.md).
