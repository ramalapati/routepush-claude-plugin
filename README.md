# RoutePush for Claude

Ask Claude about your RoutePush account in plain words: calls, WhatsApp chats, campaigns, AI voice agents and phone numbers.

**Set up:** install the plugin, run `/mcp`, choose `routepush` and sign in to RoutePush. Pick the account and look at what Claude may do: all lines except "Launch" are ticked at first, so take the tick off what it should not do. You need a RoutePush account.

**Try:**

- "How did yesterday go?"
- "Who is waiting for an answer on WhatsApp? Draft replies to the three most urgent."
- "When do people pick up the phone?"
- "Pause the reception agent until Monday 9 am."
- "Prepare a WhatsApp campaign for customers who agreed to offers."

**You stay in charge:** every message, campaign draft, new agent and pause is shown first and happens only after your yes. Only contacts are added or changed at once, which costs nothing and sends nothing. Starting a campaign and getting a phone number are approved by a signed-in person in RoutePush. Claude sees one account, only what you ticked, and never more than your own role allows. It sees the last four digits of your customers' phone numbers, unless you ask for whole numbers. RoutePush lists what Claude did, and you can end the connection there.

**Your data:** what Claude reads to answer you is sent to Anthropic. WhatsApp does not allow chats to be used to train AI models: use a business plan, or switch model training off in Claude's privacy settings, before you connect it. [Help](https://www.routepush.in/ai-assistants.html) · [Privacy policy](https://www.routepush.in/privacy-policy.html)

**In Claude Code:** `/plugin install routepush --marketplace ramalapati/routepush-claude-plugin`

## What it connects to

The plugin has no code of its own and runs nothing on your computer. It holds written instructions for Claude and the address of one server, `https://routepush.in/mcp`, which belongs to RoutePush. You sign in there with OAuth. It sends nothing anywhere else.

RoutePush switches the connection on account by account. If it is not on for yours yet, ask us.

AI voice agents and call campaigns run on RoutePush's own phone system. The plugin shows their results and prepares them. It does not make sound, pictures or video in Claude, and a signed-in person starts every campaign in RoutePush.

## Privacy and support

[Privacy policy](https://www.routepush.in/privacy-policy.html) · [Terms](https://www.routepush.in/terms.html) · [Help](https://www.routepush.in/ai-assistants.html) · sales@routepush.in
