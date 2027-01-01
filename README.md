# RoutePush for Claude

Ask Claude about your RoutePush account in plain words: WhatsApp chats and campaigns, call figures, phone numbers and spend.

**Set up:** install the plugin, connect it (in the Claude app under Connectors on the plugin's page, in Claude Code with `/mcp`) and sign in to RoutePush. Pick the account and look at what Claude may do: all lines except "Launch" are ticked at first, so take the tick off what it should not do. To let it read chats and calls, also confirm that you tell your customers. You need a RoutePush account.

**Try:**

- "How did yesterday go?"
- "Who is waiting for an answer on WhatsApp? Draft replies to the three most urgent."
- "When do people pick up the phone?"
- "How much did we spend last week, and what for?"
- "Prepare a WhatsApp campaign for customers who agreed to offers."

**You stay in charge:** Claude has to show you every WhatsApp message and campaign draft first and wait for your yes. Only contacts are added or changed at once, which costs nothing and sends nothing. Starting a WhatsApp campaign and getting a phone number are approved by a signed-in owner or manager in RoutePush. Claude sees one account, only what you ticked, and never more than your own role allows. It sees the last four digits of your customers' phone numbers, unless you ask for the whole numbers of chats or contacts. RoutePush lists what Claude did, and you can end the connection there.

**Your data:** what Claude reads to answer you is sent to Anthropic. The chats and the call list are the business's own: it is one side of each. Our terms make it responsible for its customers' consent. Before Claude can read chats, contacts or the call list, you confirm on the RoutePush page that your business tells its customers, for example in its privacy notice, that an AI assistant can read their messages, their contact details and the list of their calls with you. Without that, Claude gets none of them. [A text you can use](https://www.routepush.in/ai-assistants.html#tell). The call list says when a call was, with whom, how long it took, how it ended and what it cost. The figures of a key-press survey also say how many people pressed each key. WhatsApp does not allow chats to be used to train AI models: use a business plan, or switch model training off in Claude's privacy settings, before you connect it. [Help](https://www.routepush.in/ai-assistants.html) · [Privacy policy](https://www.routepush.in/privacy-policy.html)

**In Claude Code:** `/plugin install routepush --marketplace ramalapati/routepush-claude-plugin`

## What it does not do

- It makes no calls, by AI or otherwise.
- It cannot create, start, pause or change AI voice agents or calling campaigns.
- It gets no recordings or transcripts of calls.

RoutePush itself has those, in its own web console. Claude sees no results of campaigns with an AI agent. Of other calling campaigns, such as a recorded message or a key-press survey, it sees the figures, and their calls are in the call list. A business can have RoutePush send people a WhatsApp message after a call. That message is in the chat, like any other, and it can hold a short summary of the call.

## What it connects to

The plugin has no code of its own and runs nothing on your computer. It holds written instructions for Claude and the address of one server, `https://routepush.in/mcp`, which belongs to RoutePush. You sign in there with OAuth. It sends nothing anywhere else.

RoutePush switches the connection on account by account. If it is not on for yours yet, ask us.

## Privacy and support

[Privacy policy](https://www.routepush.in/privacy-policy.html) · [Terms](https://www.routepush.in/terms.html) · [Help](https://www.routepush.in/ai-assistants.html) · sales@routepush.in
