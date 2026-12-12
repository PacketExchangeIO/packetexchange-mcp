# Changelog

All notable changes to this repository are recorded here.

## [1.4.0] - 2026-12-12

### Added

- Interactive cards in apps that support MCP Apps: route search results as a sortable table, and a price card with a button to confirm before a call or message is sent.
- When a request needs the account owner first (the ID check, funds or a higher spend limit), apps on the latest protocol offer to open the right page.
- The server speaks MCP `2026-07-28` beside the 2025 versions, publishes a server card at `https://packetexchange.io/mcp/http/server-card`, and is listed in the MCP Registry as `io.packetexchange/mcp`.
- Signing in with a PacketExchange account at `https://packetexchange.io/mcp/connect`, the recommended way to connect. The app opens a browser, the person signs in, picks the permissions and allows. The README and security guidance describe each permission in plain words.
- The two-step quote for tools that spend money (`confirm` and `quote_id`), and the spend limits on every signed-in AI connection, with how to set your own and see each connection's activity at connected apps.
- Links to the set-up guides on the site for Claude, ChatGPT, Copilot, Cursor, Gemini, Perplexity, Mistral Vibe, Grok, VS Code and Codex.

### Changed

- The Claude Code, Cursor, VS Code and Codex configurations connect to the sign-in address. The Claude Desktop and generic configurations use an API key at `https://packetexchange.io/mcp/http` through `mcp-remote`, and every setup guide shows the API-key alternative.
- The tools reference covers every tool with its title, permissions, parameters and the quote step.

## [1.3.0] - 2026-11-11

### Added

- `px_list_routes` documents the `verification` tier on every voice listing (`cli`, `ncli`, `connected`, `not_verified`, best first) and the `verification` filter.
- `px_list_routes` documents caller ID origin pricing: the `origin_policy`, `origin_group` and `origin_price` fields and the `origin_policy` filter.

## [1.2.0] - 2026-10-12

### Changed

- `px_list_routes` returns one row per route and mobile network by default, proven routes first (`tested_desc`), with the measured `route_status`, `signal_bars`, `caller_id` and `proven_at` on each row. It takes the `per_network`, `network`, `tested` and `verified_cli` parameters and the `cli_desc` sort. Set `per_network` to false for one row per listing.

## [1.1.0] - 2026-09-23

### Added

- The Streamable HTTP endpoint, `https://packetexchange.io/mcp/http`. It is stateless, so there is no session to keep or lose.
- Setup guides and configurations for Claude Code and Codex.
- `px_get_call`, and call actions on `px_make_call` (`say`, `play`, `gather`, `pause`, `hangup`), in the tools reference.

### Changed

- API keys are sent in an `Authorization: Bearer <API key>` header. No tool takes a key as an argument, so the key never passes through the model. Every configuration reads the key from an environment variable or the client's secret store where the client supports it.
- `px_make_call` places the call asynchronously and waits up to `wait_seconds` for the result.
- The Claude Desktop, Cursor, VS Code and generic configurations use the Streamable HTTP endpoint.
- The tools reference matches the server's parameters.

## [1.0.0] - 2026-09-23

### Added

- Documentation for the hosted PacketExchange MCP server and its tools.
- Setup guides and configurations for Claude Desktop, Cursor, VS Code and other MCP clients.
- Security guidance and example prompts.
- Continuous integration that lints the Markdown and validates the configurations against JSON schemas.

[1.4.0]: https://github.com/PacketExchangeIO/packetexchange-mcp/releases/tag/v1.4.0
[1.3.0]: https://github.com/PacketExchangeIO/packetexchange-mcp/releases/tag/v1.3.0
[1.2.0]: https://github.com/PacketExchangeIO/packetexchange-mcp/releases/tag/v1.2.0
[1.1.0]: https://github.com/PacketExchangeIO/packetexchange-mcp/releases/tag/v1.1.0
[1.0.0]: https://github.com/PacketExchangeIO/packetexchange-mcp/releases/tag/v1.0.0
