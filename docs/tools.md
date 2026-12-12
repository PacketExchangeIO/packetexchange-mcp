# Tools reference

The hosted server's tools are below. Your client reads the current list from the server with `tools/list`. Each tool calls the public PacketExchange REST API, so the same permissions, limits and billing apply as for any other API caller. Parameter names below are exactly as the server declares them.

**Access** shows what a tool needs.

- **Public.** No sign-in and no key.
- **A permission, such as `sms:send`.** A signed-in connection you allowed that permission, or an API key with that scope. API keys created without scopes have full access.

No tool takes an API key as an argument. A connection is signed in, or sends its key in the `Authorization: Bearer` header (see the [setup guides](setup/)). A tool that needs an account, called on a connection without one, returns an error saying so. Read [security.md](security.md) before using account tools.

Amounts are US dollars. The platform fee is 2% of the route rate, capped at $0.001 per call or message.

## Paying for a send

`px_send_sms`, `px_make_call`, `px_send_voice_otp` and `px_verify_start` spend money, and work in two steps.

1. Call the tool as normal. It sends nothing and returns a quote with the price, what it covers, your balance and a `quote_id`.
2. Show the quote to the person. Only if they agree, call the tool again with exactly the same arguments plus `confirm: true` and that `quote_id`.

A quote is valid for 10 minutes and only for the same arguments. A quote that is never confirmed costs nothing.

In apps that show interactive cards (MCP Apps), the quote appears as a price card with a button to confirm. The button makes the same second call, with `confirm: true` and the `quote_id`, so the card can never send anything other than what was priced.

Every signed-in AI connection also has spend limits, enforced by PacketExchange. A send that a limit stops returns an error saying which limit it was. See [Spend limits](security.md#spend-limits).

## Discover

| Tool | Title | What it does | Key parameters | Access | Cost |
| --- | --- | --- | --- | --- | --- |
| `px_list_routes` | Search marketplace routes | Searches live voice and SMS routes on the marketplace. By default it returns one row per route and mobile network, proven routes first, and each row carries what PacketExchange measured on that network, `route_status` (`proven`, `weak`, `at_risk`, `untested`), `signal_bars` (0-4), `caller_id` (`full`, `replaced`, `none`, `untested`) and `proven_at`. With `per_network` set to false it returns one row per listing, and a multi-destination rate deck then shows its cheapest rate. Every voice listing also carries a `verification` tier for the whole route, best first. `cli` (International CLI) means a caller ID test showed the exact number sent. `ncli` means the test reached the phone with a different number or none. `connected` (Qualified) means an answered call or passed test with no caller ID result. `not_verified` (Untested) means not tested yet, or the latest test failed, and the route is still buyable. Listings priced by caller ID origin carry `origin_policy` (`any`, `dual`, `origin_only`), `origin_group` and `origin_price`. | `country`, `type` (`voice`, `sms`), `max_price`, `min_asr`, `cli_type` (`full_cli`, `local_cli`, `mixed_cli`, `ncli`), `route_type` (`direct`, `premium`, `standard`, `ncli`), `search`, `sort` (default `tested_desc`, also `cli_desc`), `per_network` (default true), `network`, `tested`, `verified_cli`, `verification` (`cli`, `ncli`, `connected`, `not_verified`), `origin_policy` (`any`, `dual`, `origin_only`), `limit` (1-100, default 25) | Public | Free |
| `px_route_details` | Route details | Full details for one route. Pricing, billing increment, seller-stated ASR, ACD and PDD, caller ID handling, capacity, Exchange Score and seller trust profile. | `route_id` | Public | Free |
| `px_market_summary` | Marketplace summary | Marketplace totals, with routes, destinations, and voice and SMS route counts. When the connection carries an API key, averages (capacity, ASR, ACD and price) are included too. | None | Public | Free |

ASR, ACD and PDD figures on listings are stated by the seller, not measured by PacketExchange.

Some sellers price a route by where the call originates, judged by the caller ID sent. With `origin_policy` `dual`, `origin_price` applies when the call presents a valid caller ID from `origin_group` (`EEA`, which is the 27 EU countries, Iceland, Liechtenstein and Norway) and `price` applies to every other call. With `origin_only`, the route carries only calls with a caller ID from `origin_group`, and other calls go to your next route. The route status and caller ID results on per-network rows are measured by PacketExchange, from real calls and its own caller ID tests to phones on each network.

## Route

| Tool | Title | What it does | Key parameters | Access | Cost |
| --- | --- | --- | --- | --- | --- |
| `px_resolve_route` | Preview Smart Routing for a number | Previews which route Smart Routing would pick for a number, with up to four ranked alternatives, from the public marketplace and any private routes you have connected. Places nothing. | `to` (E.164), `type` (`voice`, `sms`, default `voice`), `strategy` (`cheapest`, `balanced`, `best_quality`, default `balanced`) | `routes:read` | Free |
| `px_purchase_route` | Connect a marketplace route | Connects a marketplace route to your account and returns its SIP credentials. The account must have passed the ID check, and a test key is refused. | `route_id` | `purchases:write` | No upfront charge. Traffic you then send over the route is billed per minute or message. |
| `px_list_purchases` | List connected routes | Lists the routes you have connected, with status, pricing and SIP credentials. SIP passwords come back only with `purchases:write` or a full-access key, and never to a test key. | None | `account:read` or `purchases:write` | Free |

`px_purchase_route` and `px_list_purchases` return SIP usernames and passwords. Those credentials become part of the conversation. See [security.md](security.md).

## Send

| Tool | Title | What it does | Key parameters | Access | Cost |
| --- | --- | --- | --- | --- | --- |
| `px_send_sms` | Send an SMS | Sends one SMS over an SMS route you have connected. Omit `route_id` and Smart Routing picks among them. Returns the message id, segment count and cost. | `to` (E.164), `from` (sender ID or number), `message` (up to 1,600 characters), `route_id` (omit for Smart Routing), `strategy`, `confirm`, `quote_id` | `sms:send` | Route price per segment plus the platform fee. Two steps, see [Paying for a send](#paying-for-a-send). |
| `px_make_call` | Place a voice call | Places one outbound call asynchronously and waits up to `wait_seconds` for it to end. Returns the final status, duration, cost, hangup reason and gathered digits or, if the call is still running, its call id and live status. | `to` (E.164), `from` (caller ID, E.164), `route_id`, `strategy`, `max_duration` (10-3600 seconds, default 300), `actions`, `language`, `wait_seconds` (0-50, default 20), `confirm`, `quote_id` | `voice:send` | Route price per minute plus the platform fee. Unanswered calls cost nothing. The worst-case cost of `max_duration` is reserved up front and the unused part released when the call ends. Two steps. |
| `px_get_call` | Get call status | Reads one call. Live status (`queued`, `ringing`, `answered`, then `completed`, `no_answer`, `busy` or `failed`), timestamps, duration, cost, hangup reason and the digits collected by `gather` actions. | `call_id` | `voice:send` | Free |

`actions` run in order once the call is answered.

| Action | Example | What it does |
| --- | --- | --- |
| `say` | `{"say": "Your order has shipped."}` | Speaks up to 500 characters. An optional `language` overrides the call's default. |
| `play` | `{"play": "https://example.com/notice.mp3"}` | Plays an MP3 of up to 2 MB from an https URL. |
| `gather` | `{"gather": {"digits": 1, "timeout": 5, "say": "Press 1 to confirm."}}` | Collects up to `digits` keypad presses (1-20), waiting `timeout` seconds (1-30) for the first. Optional `finishOnKey`, `tries` (1-3), and a `say` or `play` prompt. |
| `pause` | `{"pause": 2}` | Waits 1-10 seconds. |
| `hangup` | `{"hangup": true}` | Ends the call. Must be last. |

The call ends when the actions finish. Gathered digits are reported when the call ends, so read them with `px_get_call` once the status is final. There is no charge for spoken text. Test keys simulate the call and run no actions.

`px_send_sms` returns the send-time outcome (accepted, sent or failed). The delivery outcome, reported as delivered only when the route returns a delivery receipt, is available from the REST API (`GET /comms/sms/{messageId}`) and the `sms.delivered` and `sms.failed` webhooks.

## Verify

| Tool | Title | What it does | Key parameters | Access | Cost |
| --- | --- | --- | --- | --- | --- |
| `px_verify_start` | Start a 2FA verification | Starts a phone verification. It generates a code, stores only a keyed hash of it, and sends it by SMS or by a call that reads it out. Returns a verification id, never the code. | `to` (E.164), `channel` (`sms`, `voice`), `length` (4-10, default 6), `language`, `brand`, `expiry_seconds` (60-3600, default 600), `from`, `strategy` (default `best_quality`), `confirm`, `quote_id` | `verify:write` | Billed as the SMS or call that carries the code. Two steps. |
| `px_verify_check` | Check a 2FA code | Checks the code the person entered. Returns `approved`, `denied`, `expired` or `max_attempts`, and the attempts remaining. | `verification_id`, `code` | `verify:write` | Free |
| `px_send_voice_otp` | Send a one-time code by voice call | Calls a number and reads a passcode digit by digit, then hangs up. You check the code yourself. Returns as soon as the call is dialled. | `to` (E.164), `code` (4-10 digits, or omit to generate one), `length`, `language`, `repeat` (1-5, default 3), `from`, `brand`, `return_code`, `strategy` (default `best_quality`), `confirm`, `quote_id` | `voice:send` | Route price per minute plus the platform fee. Two steps. |

Voice languages, for passcodes and for `say` actions, are `en`, `es`, `fr`, `de`, `pt` and `hi`. For SMS verification, `ar` is also available.

A verification allows five check attempts and can be approved once. Verification codes and voice passcodes share the same limits, which are five codes per number per hour, 30 seconds between codes to the same number, 20 per number range per hour and 1,000 per account per day. Embargoed destinations, premium-rate and high-risk ranges, and numbers on your do-not-contact list are refused.

## Account

| Tool | Title | What it does | Key parameters | Access | Cost |
| --- | --- | --- | --- | --- | --- |
| `px_get_balance` | Account balance | Current balance and test credit. Only the balance pays for live calls and messages. | None | `account:read` | Free |
| `px_list_transactions` | Billing transactions | Recent billing transactions, newest first. Charges are negative, credits positive. | `limit` (1-100, default 20) | `account:read` | Free |

## Test keys

API keys that start with `px_test_sk_` simulate calls and messages against test credit instead of the balance, with no real delivery. Test credit is only available on accounts it has been granted to. Check it with `px_get_balance`. Connecting a route has no test mode, so `px_purchase_route` refuses a test key with `TEST_KEY_NOT_ALLOWED`.
