---
name: connect
description: Connect RoutePush to Claude, check the connection, or change what Claude may do. Use when the user asks to set up, check or disconnect RoutePush, asks how to let Claude answer customers, send, prepare or change something, or how to allow it less, or when its tools are missing or ask for a sign-in.
---

# Connect RoutePush

Give only the steps for the program the user is in, and one question to try first, in at most 80 words together. Explain the lines of the table only if the user asks.

1. If the RoutePush tools are there and the user wants Claude to do more or less, go to step 3. If they are there and the user only wants to connect or check, call `whatsapp_status` or `get_analytics` once. When it answers, say in one or two lines that the connection works, and stop.
2. If they are missing or ask for a sign-in:
   - In Claude Code: run `/mcp`, choose `routepush` and sign in within 5 minutes. If the browser says that it cannot reach localhost, paste the address from the browser into the box that `/mcp` shows, never into the chat. If that box is gone, start the sign-in again.
   - In the Claude app: open Customize (in some versions Plugins), then Connectors, choose RoutePush and sign in. If it is not in the list: choose + Add, then Add custom connector, paste `https://routepush.in/mcp`, Continue, keep OAuth as the sign-in method, Add, then sign in. On a Team or Enterprise plan an owner adds it first, under Organization settings, Connectors.
   - A RoutePush page opens. The user signs in there, picks the account, looks at what Claude may do and presses Allow. All lines except "Launch" are ticked at first: take the tick off what Claude shall not do.
   - For the line "Customers" the page asks them to confirm that they tell their customers that an AI assistant can read their messages, their contact details and the list of their calls. They confirm it only if it is true. A text for it: https://www.routepush.in/ai-assistants.html#tell. If they do not want to, they take the tick at "Customers" away: then Claude gets no chats, contacts or call list.
   - With Claude Code that page says "RoutePush does not know this program", because the answer goes to a program on this computer. That is normal if the user started the sign-in just now. If not, they press Cancel.
3. If this connection can already do no more than the user wants, say so, add that every new sign-in starts with all lines except "Launch" ticked, and stop. No sign-in lets Claude make calls, prepare or start campaigns of calls, change AI agents, or get recordings or transcripts of calls: say that this is done in RoutePush itself, and stop. If the tool for something else is missing, say in one sentence what Claude cannot do yet. There are three reasons: the line was not ticked, the feature is off for the account (ask RoutePush support), or the user's role in RoutePush is too low. For the first one, and to allow Claude less, the user signs in again:
   - In Claude Code: `/mcp`, `routepush`, Re-authenticate.
   - In the Claude app: Customize, Connectors, RoutePush, disconnect it, then connect it again.
   - On the RoutePush page that opens: all lines except "Launch" are ticked at first, also those the user left out before. So always say: take the tick off what Claude shall not do, then press Allow. "Launch" must be ticked by hand if it is wanted. Only if the user asks: a grey line cannot be ticked, and the reason stands under it.

What Claude may do, as the lines on that page say it:

| Line on the page | What it opens |
|---|---|
| Reports: see the figures of your calls and campaigns, your numbers and what you spent | Reading only |
| Customers: read your WhatsApp chats, contacts and the list of your calls | Reading only. No recordings or transcripts of calls. Only after the user confirmed that the customers are told |
| Messages: answer customers and send approved templates | Each message is shown to the user first |
| Manage: update contacts and prepare WhatsApp campaigns | Contacts are changed at once. Campaign drafts are shown to the user first |
| Launch: ask to start a WhatsApp campaign or get a phone number | An owner or manager approves each one in RoutePush. Not ticked at first |

The page AI assistants in RoutePush (Settings) shows the connections, what assistants did, and the requests that wait for a yes. Disconnect there ends a connection at once. Nothing can be ticked there, so do not send the user there to allow more. If RoutePush says that AI assistants are not switched on for the account yet, the user asks RoutePush support for it.

Never ask for a password, a one-time code or an API key in the chat. If the user pastes one, do not repeat it and tell them to change it.

Answer in the language and the letters the user writes in: Telugu or Hindi typed in English letters gets the same back, in plain letters as people type it, without marks such as ā or ṭ. Use plain words instead of the names of the tools, and give a name if the user asks for it.
