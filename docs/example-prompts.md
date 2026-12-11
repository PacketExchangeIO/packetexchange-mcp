# Example prompts

Prompts that work well once the server is connected. Phone numbers below use the UK range reserved for drama and testing (`+44 7700 900xxx`). Replace them with numbers you are allowed to contact.

## Explore the marketplace

These use public tools only. They need no account and cost nothing.

- "What are the five cheapest voice routes to Kenya on PacketExchange? Show the price per minute, caller ID type and seller-stated ASR."
- "Compare full CLI and no-CLI voice routes to Nigeria. What is the price difference?"
- "Give me a summary of the PacketExchange marketplace right now."
- "Show me the full details of the cheapest direct voice route to the United Kingdom, including its billing increment and Exchange Score."

## Plan before you spend

- "Using PacketExchange, which route would Smart Routing choose for +447700900123 with the cheapest strategy? Don't place any calls."
- "What is my PacketExchange balance, and what were my last ten transactions?"

## Verify a phone number

- "Start an SMS verification for +447700900123 with the brand name Acme. I'll tell you the code the user types."
- "The user entered 482913. Check it against that verification and tell me whether it was approved."
- "Start a voice verification for +447700900123 in Spanish."

## Send transactional messages

- "Send an SMS to +447700900123 from Acme saying: Your table for two at 7pm tonight is confirmed. Reply to this number to change it."
- "Call +447700900123 from +447700900456 with a 60-second limit and tell me how the call ended and what it cost."
- "Call +447700900123 from +447700900456. When they answer, say: This is Acme Dental confirming your appointment tomorrow at 10am. Press 1 to confirm or 2 to cancel. Collect one digit, then tell me which key they pressed."
- "Check on that call again and tell me its status, cost and the digit collected."

Anything that spends money comes back as a quote first, with the price, what it covers and your balance. The agent shows it to you and sends only once you agree. If a send is refused because of a spend limit, the error says which limit stopped it.

## Tips

- Name PacketExchange in the prompt when several MCP servers are connected, so the agent picks the right tools.
- Ask for amounts in US dollars with the unit ("per minute", "per message") to avoid ambiguity.
- ASR and ACD on listings are stated by the seller. Ask the agent to label them that way when it compares routes.
