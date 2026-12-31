---
name: daily-summary
description: Short summary of a day or week in RoutePush - calls, answer rate, WhatsApp, spend and what needs attention. Use for "how was yesterday", "daily report", "this week's numbers", "how much did we spend".
---

# Daily summary

1. Call `get_analytics`. "Yesterday" and "today" mean days in India. Without a day from the user, take yesterday.
2. For a comparison, call it a second time, for the day or the week before alone. Do not use `by_day` for this: its days do not run from midnight in India.
3. If the account uses WhatsApp, call `list_chats` with `waiting: true` and `limit: 25` to count who is waiting. With a `next_cursor` it is more than 25. A bot's answer ends the waiting, so people who heard only from a bot are not in this list. Asked who is waiting, use the skill waiting-chats, also when you have this list already.
4. `campaigns_running_now` is about this moment only. For what ran in the period, call `list_campaigns` with `limit: 50` and look at `started` and `finished`, then `campaign_results` for those that ran in it, at most three. Never say that no campaign ran without this look: a WhatsApp broadcast is often what the money went for.
5. If the account has AI agents, call `list_agents` to see whether one is paused.

If the user asked about one thing only, such as spend, give that and the comparison in one or two sentences and stop: no other figures. Asked what the money went for, add one short line for each kind of spend, the largest first, with the campaign behind it. Otherwise answer in at most 80 words, without a table, in this order:

- **Result:** calls, share answered, WhatsApp messages sent and delivered, spend in rupees.
- **Change:** what went up or down against the period before, with both numbers.
- **Needs attention:** how many customers wait and the most urgent one of them, a low wallet, a campaign with few answers, a paused agent.

Leave out what the account does not use, and what is zero in both periods.

## Rules

- A value that is `null` was not counted. Say "not counted", never zero. Only `answer_rate_percent` is also `null` when there were no calls. If a note changes how a figure must be read, say it in a few words. Leave the other notes out.
- `calls` are the calls in both directions, without those of AI agents. These are in `ai_agents`: dialed and received. Do not add the two without saying so.
- "Answered" in `calls` means that somebody or a machine picked up, not that anybody listened to the end.
- Do not explain a change with a reason the figures do not show. Say what to check instead.
- WhatsApp `sent` counts every message, also the free answers of a bot. Only templates cost money, and no figure here counts them: do not call these messages templates.
- Offer to send, prepare or pause something only if the tool for it is there (`reply`, `create_campaign`, `set_agent_state`).
- Answer in the language and the letters the user writes in: Telugu or Hindi typed in English letters gets the same back, in plain letters as people type it, without marks such as ā or ṭ. Write the names of the three parts in that language too. In Telugu, yesterday is "ninna" and the day before it "monna". Do not name the tools to the user.
