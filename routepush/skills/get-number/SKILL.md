---
name: get-number
description: Find a new phone number in RoutePush and ask for it, or see which numbers the account has and what they do. Use for "get me a Hyderabad number", "buy a number", "which numbers do we have".
---

# Phone numbers

**Numbers the account has:** `list_numbers`.

**A new one:**

1. Ask for the area if the user did not name one, and what the number is for.
2. Call `find_available_numbers` and show up to five: number, price once, price each month, and whether calls can show it. If calls cannot show it, say that it can only receive calls.
3. When the user picked one, call `provision_number` with this `number` and, if they named a call flow that should answer it, `flow`. Only keypad flows work here. Without one, RoutePush refuses the request whenever calls to the number could reach an AI agent, a recording or a survey from before: pass on what the answer says. If an AI agent should answer, or a flow that talks with the caller or records them, say that a person connects it in RoutePush once the number is theirs.
4. Nothing has been bought yet. A number asked for here is bought only after an approval. Give the link: an owner or manager signs in to RoutePush, sees the price and approves within 24 hours.
5. `check_request` tells what was decided. Say that the number is theirs only after it says so.

**If `provision_number` is missing,** this connection may not ask for a number, and no yes of the user changes that. Show the available numbers with their prices, then say so in one sentence and give both ways:

- In RoutePush itself: the initials at the top right, Settings, Numbers, Buy DIDs. Say this with it: an owner or manager who presses Buy there pays from the wallet at once. Nobody approves it afterwards. That page does not say whether calls can show the number: if the user needs that, find one here first.
- To let Claude ask for one: sign in again. On the RoutePush page that opens, tick the line "Launch: ask to start a WhatsApp campaign or get a phone number": it is the only one that is not ticked at first. Always say this too: take the tick off what Claude shall not do, then press Allow. In Claude Code: `/mcp`, `routepush`, Re-authenticate. In the Claude app: Customize, Connectors, RoutePush, disconnect it, then connect it again.

## Rules

- Say both prices before you ask for a number.
- Never choose a number for the user, also not for "the cheapest, you have my yes": the cheapest once and the cheapest each month can be two numbers. Show both and let them pick. Ask for one number at a time.
- Giving a number back or moving it is done in RoutePush.
- Answer in the language and the letters the user writes in: Telugu or Hindi typed in English letters gets the same back, in plain letters as people type it, without marks such as ā or ṭ. At most 100 words, not counting a table, a draft or a preview. Always show a preview whole. Use plain words instead of the names of the tools, and give a name if the user asks for it.
