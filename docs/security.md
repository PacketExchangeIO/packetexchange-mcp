# Security guidance

An agent connected to PacketExchange can spend your balance, send messages and place calls. Set it up the way you would set up any other integration that can move money.

## How a connection reaches your account

### Signing in (recommended)

- Your app connects to `https://packetexchange.io/mcp/connect`, opens a browser, and you sign in with your PacketExchange account (OAuth 2.1). You pick the permissions the app gets and allow it.
- There is no key to paste, so nothing secret goes into a configuration file, a prompt or the conversation.
- Each connected app is listed at [packetexchange.io/dashboard/settings/connected-apps](https://packetexchange.io/dashboard/settings/connected-apps) with its activity. Disconnect it there at any time.

### API keys

- Scripts and servers that cannot sign in use `https://packetexchange.io/mcp/http` and send the key in an `Authorization: Bearer <key>` header. That header is the only place the server reads a key from. No tool takes a key as an argument.
- The key therefore never passes through the model and is not stored in the conversation history. It lives in your client configuration, an environment variable or your client's secret store, depending on the client (see the [setup guides](setup/)).
- Protect the key where your client keeps it. A configuration file that contains a key must not be shared or committed, and a key in an environment variable is visible to every program started from that environment.

The three public tools (`px_list_routes`, `px_route_details`, `px_market_summary`) work without signing in or a key. Anything a tool returns does enter the conversation, and some results contain credentials (see below).

## Spend limits

Every signed-in AI connection has spend limits, enforced by PacketExchange.

| Limit | Automatic | Once the account has passed the ID check and is 30 days old |
| --- | --- | --- |
| Spending a day | $10 | $50 |
| Spending on one send | $2 | $10 |
| Sends a minute | 5 | 20 |
| Calls at once | 1 | 3 |

The automatic limits also refuse premium-rate and high-risk numbers. The account owner can set their own limits, including the dialling codes allowed, at [connected apps](https://packetexchange.io/dashboard/settings/connected-apps). A send that a limit stops returns an error saying which limit it was. API keys can carry the same limits, set on the key.

Tools that spend money also ask first. The first call returns a quote and sends nothing, and the agent must call again with `confirm: true` and the quote's `quote_id` once you agree. See [tools.md](tools.md#paying-for-a-send).

## Recommendations

1. **Start with the public tools.** Searching routes and reading market data needs no account at all.
2. **Allow only the permissions the app needs.** When you sign in, the app asks for permissions and you choose. For example:

   | Use | Permissions |
   | --- | --- |
   | Preview routes, and read your balance and connected routes | `routes:read`, `account:read` |
   | Phone verification | `verify:write` |
   | Send SMS | `sms:send` |
   | Place and follow calls, or read codes out by voice | `voice:send` |
   | Connect marketplace routes | `purchases:write` |

3. **Set limits you are comfortable with.** Lower the limits or restrict the dialling codes for a connection at [connected apps](https://packetexchange.io/dashboard/settings/connected-apps). Test with a small amount of credit.
4. **Read the quote before you agree.** The agent shows you the price and what it covers before anything is sent. Configure your client to ask for approval before it calls tools that spend money or change state. Their descriptions say so.
5. **For API keys, create a dedicated key.** At [packetexchange.io/dashboard/api-keys](https://packetexchange.io/dashboard/api-keys), create a key used for nothing else, with only the scopes it needs, an expiry date and its own limits. Scopes use the same names as the permissions above. Avoid full-access keys (keys created without scopes).
6. **Never paste an API key into a chat.** The server never needs it there. Do not put keys in prompts, shared conversations, screenshots, issues or configuration files that are committed to version control.
7. **Watch for credentials in results.** `px_purchase_route` and `px_list_purchases` return SIP passwords. These end up in the conversation history.

## If a connected app does something you did not expect

1. Disconnect it at [connected apps](https://packetexchange.io/dashboard/settings/connected-apps).
2. Check its activity on the same page, and your recent transactions.
3. If you see activity you did not make, email [support@packetexchange.io](mailto:support@packetexchange.io) with the app's name and the time range.

## If a key is exposed

1. Revoke it at [packetexchange.io/dashboard/api-keys](https://packetexchange.io/dashboard/api-keys). Revocation takes effect straight away.
2. Check recent activity with the dashboard's API usage and transaction views.
3. Create a new key with the scopes you need.
4. If you see activity you did not make, email [support@packetexchange.io](mailto:support@packetexchange.io) with the key's label and the time range.

## Sending responsibly

Use PacketExchange only for messages and calls the recipient expects, such as verification codes, account alerts, appointment reminders and similar transactional traffic to people who have agreed to receive it. Check an agent's plan before it sends to more than one number.

## Reporting a vulnerability

See [SECURITY.md](../SECURITY.md).
