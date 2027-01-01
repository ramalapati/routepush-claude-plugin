---
name: daily-summary
description: Short summary of a day or week in RoutePush - calls, answer rate, WhatsApp, spend and what needs attention. Use for "how was yesterday", "daily report", "this week's numbers", "how much did we spend".
---

# Daily summary

1. Call `get_analytics`. "Yesterday" and "today" mean days in India. Without a day from the user, take yesterday.
2. For a comparison, call it a second time, for the day or the week before alone. Do not use `by_day` for this: its days do not run from midnight in India.
3. If the account uses WhatsApp, call `list_chats` with `waiting: true` and `limit: 25` to count who is waiting. With a `next_cursor` it is more than 25. A bot's answer ends the waiting. So call it once more with `waiting: false`, `status: all`, `limit: 50` and `since` three days ago, and count the chats with `answered_by` "bot" or "ai" whose `waiting_since` is empty, without those where the last message is a broadcast and `free_text_until` is `null`: no person has answered these yet. Asked who is waiting, use the skill waiting-chats, also when you have these lists already.
4. `campaigns_running_now` is about this moment only. For what ran in the period, call `list_campaigns` with `limit: 50` and look at `started` and `finished`, then `campaign_results` for those that ran in it, at most three. Never say that no campaign ran without this look: a WhatsApp broadcast is often what the money went for. Campaigns of AI agents are not in that list.

If the user asked about one thing only, such as spend, give that and the comparison in one or two sentences. Asked what the money went for, add one short line for each kind of spend, the largest first, with the name of the campaign behind it, not its results. Then stop: no other figures. Otherwise, also when asked for the day and its cost together, answer in at most 80 words, without a table, in this order:

- **Result:** calls, share answered, WhatsApp messages sent and delivered, spend in rupees and, if the user asked why, what most of it went for.
- **Change:** what went up or down against the period before, with both numbers.
- **Needs attention:** how many customers wait and the most urgent one of them, in how many more chats only the bot answered, a low wallet, a campaign with few answers.

Leave out what the account does not use, and what is zero in both periods.

## Rules

- A value that is `null` was not counted. Say "not counted", never zero. Only `answer_rate_percent` is also `null` when there were no calls. If a note changes how a figure must be read, say it in a few words. Leave the other notes out.
- `calls` are the calls made and received together: say so, not that they came in. The calls of AI agents are not among them: if a note says so, pass it on in a few words, and that they are in RoutePush itself. Spend is all that left the wallet, also for the calls of AI agents.
- "Answered" in `calls` means that somebody or a machine picked up, not that anybody listened to the end.
- Do not explain a change with a reason the figures do not show. Say what to check instead.
- WhatsApp `sent` counts every message, also the free answers of a bot. Only templates cost money, and no figure here counts them: do not call these messages templates.
- Times ending in +00:00 are not India time: add 5 hours 30 minutes. From 18:30 on, that is already the next day in India: write its date then, not "today". Give the user India time only.
- Offer to send or prepare something only if the tool for it is there (`reply`, `create_campaign`).
- Answer in the language and the letters the user writes in: Telugu or Hindi typed in English letters gets the same back, in plain letters as people type it, without marks such as ā or ṭ. Write the names of the three parts in that language too. In Telugu, yesterday is "ninna" and the day before it "monna". Use plain words instead of the names of the tools, and give a name if the user asks for it.
