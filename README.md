<p align="center">
  <a href="https://packetexchange.io"><img src="assets/banner.png" alt="PacketExchange MCP server" width="100%"></a>
</p>

<p align="center">Connect AI agents and MCP clients to the PacketExchange voice and SMS marketplace.</p>

<p align="center">
  <a href="https://github.com/PacketExchangeIO/packetexchange-mcp/actions/workflows/ci.yml"><img src="https://github.com/PacketExchangeIO/packetexchange-mcp/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
  <a href="https://smithery.ai/servers/packetexchange/voice-sms"><img src="https://smithery.ai/badge/packetexchange/voice-sms" alt="Smithery"></a>
</p>

PacketExchange runs a hosted [Model Context Protocol](https://modelcontextprotocol.io) server. Once your AI app is connected, it can search the marketplace, compare routes, verify a phone number, send an SMS, place a call and follow it, and check your balance.

You connect by signing in with your PacketExchange account. Your app opens a browser, you sign in, choose what the app may do and allow it. There is nothing to install and no key to paste.

This repository holds the documentation and ready-to-use client configurations. The server runs at PacketExchange, so there is nothing to build or host.

## Server

| | |
| --- | --- |
| Sign-in address (recommended) | `https://packetexchange.io/mcp/connect` |
| API-key address | `https://packetexchange.io/mcp/http`, for scripts and servers that cannot sign in |
| Transport | Streamable HTTP, stateless (every request stands alone, with no session to keep) |
| Sign-in | OAuth 2.1 with your PacketExchange account. You choose the permissions the app gets. |
| API key | Optional `Authorization: Bearer <API key>` header on the API-key address. The three public tools work without it. |
| Protocol | MCP `2026-07-28`, with the 2025 versions still served to older clients |
| Tools | Described in [docs/tools.md](docs/tools.md). Your client reads the current list from the server with `tools/list`. |
| Server card | `https://packetexchange.io/mcp/http/server-card` |
| Registry name | `io.packetexchange/mcp` in the [MCP Registry](https://registry.modelcontextprotocol.io) |

## Install

Pick your app. Each guide on the site walks through the steps, and is also available as Markdown by adding `.md` to its address (for example [packetexchange.io/mcp/claude.md](https://packetexchange.io/mcp/claude.md)).

| App | Guide on the site | Guide in this repository | Configuration |
| --- | --- | --- | --- |
| Claude on the web and desktop | [/mcp/claude](https://packetexchange.io/mcp/claude) | [claude-desktop.md](docs/setup/claude-desktop.md) | Added in Claude as a custom connector, or [configs/claude-desktop.json](configs/claude-desktop.json) with an API key |
| Claude Code | [/mcp/claude](https://packetexchange.io/mcp/claude) | [claude-code.md](docs/setup/claude-code.md) | [configs/claude-code.json](configs/claude-code.json) |
| ChatGPT | [/mcp/chatgpt](https://packetexchange.io/mcp/chatgpt) | [other-clients.md](docs/setup/other-clients.md) | Added in ChatGPT |
| Copilot | [/mcp/copilot](https://packetexchange.io/mcp/copilot) | [vscode.md](docs/setup/vscode.md) | [configs/vscode.json](configs/vscode.json) |
| Cursor | [/mcp/cursor](https://packetexchange.io/mcp/cursor) | [cursor.md](docs/setup/cursor.md) | [configs/cursor.json](configs/cursor.json) |
| Gemini and Antigravity CLI | [/mcp/gemini](https://packetexchange.io/mcp/gemini) | [other-clients.md](docs/setup/other-clients.md) | Added in the app, or with one command |
| Perplexity | [/mcp/perplexity](https://packetexchange.io/mcp/perplexity) | [other-clients.md](docs/setup/other-clients.md) | Added in Perplexity |
| Mistral Vibe | [/mcp/mistral](https://packetexchange.io/mcp/mistral) | [other-clients.md](docs/setup/other-clients.md) | Added in Vibe |
| Grok | [/mcp/grok](https://packetexchange.io/mcp/grok) | [other-clients.md](docs/setup/other-clients.md) | Added in Grok |
| VS Code | [/mcp/vscode](https://packetexchange.io/mcp/vscode) | [vscode.md](docs/setup/vscode.md) | [configs/vscode.json](configs/vscode.json) |
| Codex | [/mcp/codex](https://packetexchange.io/mcp/codex) | [codex.md](docs/setup/codex.md) | [configs/codex.toml](configs/codex.toml) |
| Any other MCP client | | [other-clients.md](docs/setup/other-clients.md) | [configs/generic-stdio.json](configs/generic-stdio.json) (API key) |

In a client that reads an `mcpServers` file, the whole set-up is the address:

```json
{
  "mcpServers": {
    "packetexchange": {
      "url": "https://packetexchange.io/mcp/connect"
    }
  }
}
```

In Claude Code it is one command:

```sh
claude mcp add --transport http packetexchange https://packetexchange.io/mcp/connect
```

The first time the client connects, your browser opens the PacketExchange sign-in. Sign in, pick the permissions and allow.

## Quick start

With the server connected, try a public tool. These cost nothing:

- "What are the five cheapest voice routes to Kenya on PacketExchange? Include the seller-stated ASR."
- "Give me a summary of the PacketExchange marketplace right now."

More in [docs/example-prompts.md](docs/example-prompts.md).

## Tools

| Group | Tool | Title | Notes |
| --- | --- | --- | --- |
| Discover | `px_list_routes` | Search marketplace routes | Public, read only |
| | `px_route_details` | Route details | Public, read only |
| | `px_market_summary` | Marketplace summary | Public, read only |
| Route | `px_resolve_route` | Preview Smart Routing for a number | Read only |
| | `px_purchase_route` | Connect a marketplace route | No upfront charge |
| | `px_list_purchases` | List connected routes | Read only |
| Send | `px_send_sms` | Send an SMS | Spends money |
| | `px_make_call` | Place a voice call | Spends money |
| | `px_get_call` | Get call status | Read only |
| Verify | `px_send_voice_otp` | Send a one-time code by voice call | Spends money |
| | `px_verify_start` | Start a 2FA verification | Spends money |
| | `px_verify_check` | Check a 2FA code | Free |
| Account | `px_get_balance` | Account balance | Read only |
| | `px_list_transactions` | Billing transactions | Read only |

`px_make_call` can speak text, play audio and collect keypad digits once the call is answered. It waits a short time for the result. If the call is still running, `px_get_call` reads its status, cost and gathered digits later.

The full reference, with parameters, permissions and cost notes, is in [docs/tools.md](docs/tools.md).

### In apps that show interactive cards

Apps that support MCP Apps show a route search as a table you can sort and filter, and the price of a call or message as a card before anything is sent. The price card has a button to confirm, which makes the same second call described under [Costs](#costs). Apps without cards get the same results as text.

### When something needs you

Some requests need the account owner first, such as passing the ID check, adding funds or raising a spend limit. The tool result says which, with a link to the page. Apps on the latest protocol offer to open that page for you.

## Authentication

### Sign in (recommended)

Connect to `https://packetexchange.io/mcp/connect`. Your app opens a browser, you sign in with your PacketExchange account, pick the permissions and allow. There is no key to paste.

An app can ask for these permissions, and you choose which to give:

| Permission | Lets the app |
| --- | --- |
| `routes:read` | Preview which route Smart Routing would use for a number |
| `account:read` | Read your balance, transactions and connected routes |
| `voice:send` | Place calls, read codes out by voice and check call status |
| `sms:send` | Send SMS |
| `verify:write` | Send and check verification codes |
| `purchases:write` | Connect marketplace routes to your account |

You can see each connected app and its activity at [packetexchange.io/dashboard/settings/connected-apps](https://packetexchange.io/dashboard/settings/connected-apps), and disconnect it there at any time.

### API key

Scripts and servers that cannot sign in use `https://packetexchange.io/mcp/http` with an `Authorization: Bearer <API key>` header. Create keys at [packetexchange.io/dashboard/api-keys](https://packetexchange.io/dashboard/api-keys). Live keys start `px_live_sk_` and test keys start `px_test_sk_`.

- The key goes only in the header, configured once in your client. No tool takes a key as an argument, so the key never passes through the model or into the conversation.
- The public tools (`px_list_routes`, `px_route_details`, `px_market_summary`) work on this address without a key.
- Use a dedicated key with only the scopes the agent needs. Read [docs/security.md](docs/security.md) before using account tools.

## Costs

Calls and messages are paid from your prepaid balance at the route price plus the platform fee (2% of the route rate, capped at $0.001 per call or message). See [pricing](https://packetexchange.io/pricing) for details.

Tools that spend money work in two steps. The first call sends nothing and returns a quote with the price, what it covers, your balance and a `quote_id`. The agent shows you the quote, and only when you agree calls again with `confirm: true` and that `quote_id`. A quote is valid for 10 minutes and only for the same arguments, and a quote that is never confirmed costs nothing. An unanswered call costs nothing either.

Every signed-in AI connection has spend limits, enforced by PacketExchange.

| Limit | Automatic | Once the account has passed the ID check and is 30 days old |
| --- | --- | --- |
| Spending a day | $10 | $50 |
| Spending on one send | $2 | $10 |
| Sends a minute | 5 | 20 |
| Calls at once | 1 | 3 |

The automatic limits also refuse premium-rate and high-risk numbers. The account owner can set their own limits, including the dialling codes allowed, and see each connection's activity at [connected apps](https://packetexchange.io/dashboard/settings/connected-apps). A send that a limit stops returns an error saying which limit it was. API keys can carry the same limits, set on the key.

## Good to know

- ASR and ACD figures on listings are stated by the seller, not measured by PacketExchange.
- `px_send_sms` returns the send-time outcome (accepted, sent or failed). The delivery outcome, when the route returns a delivery receipt, is available from the REST API (`GET /comms/sms/{messageId}`) and the `sms.delivered` and `sms.failed` webhooks.
- Voice passcodes and spoken call actions can use English, Spanish, French, German, Portuguese and Hindi.
- Test keys (`px_test_sk_...`) simulate calls and messages against test credit. Connecting a route needs a live key, so a test key is refused with `TEST_KEY_NOT_ALLOWED`.
- Use PacketExchange for transactional messages and calls to people who expect them, such as verification codes, alerts and appointment reminders.

## Links

- [MCP server overview](https://packetexchange.io/mcp)
- Set-up guides for [Claude](https://packetexchange.io/mcp/claude), [ChatGPT](https://packetexchange.io/mcp/chatgpt), [Copilot](https://packetexchange.io/mcp/copilot), [Cursor](https://packetexchange.io/mcp/cursor), [Gemini](https://packetexchange.io/mcp/gemini), [Perplexity](https://packetexchange.io/mcp/perplexity), [Mistral Vibe](https://packetexchange.io/mcp/mistral), [Grok](https://packetexchange.io/mcp/grok), [VS Code](https://packetexchange.io/mcp/vscode), [Codex](https://packetexchange.io/mcp/codex)
- [Connected apps](https://packetexchange.io/dashboard/settings/connected-apps)
- [API keys](https://packetexchange.io/dashboard/api-keys)
- [Pricing](https://packetexchange.io/pricing)
- [Developers](https://packetexchange.io/developers)
- [API reference](https://packetexchange.io/api-docs)
- [OpenAPI specification](https://github.com/PacketExchangeIO/packetexchange-openapi)
- Support at [support@packetexchange.io](mailto:support@packetexchange.io)

## License

The documentation and configurations in this repository are released under the [MIT License](LICENSE).
