---
name: campaign-report
description: Report how a RoutePush campaign went, on WhatsApp or by calls with a recorded message or key presses - reach, answers, cost - and compare campaigns. It makes no calls. Use for "how did the survey go", "campaign results", "which campaign worked better".
---

# Campaign report

1. Asked about campaigns of AI agents: say at once that this connection does not have them, and that they are in RoutePush itself, under Voice Campaigns, Broadcast. A poll also has a report there, under Survey Report, for an owner or manager. Otherwise find it with `list_campaigns`. If the name fits several, show them with their dates and ask which one. If it is not there, say so, and that campaigns of AI agents are not in this list.
2. Call `campaign_results` for each campaign, at most five.
3. If the user asks why, or when people answer, use `query_calls` with that campaign and `group_by: hour` or `outcome`. It knows calls only, no WhatsApp campaigns.

Show:

- One line with the result: "4,210 of 10,000 people answered, and 1,350 of them pressed a key."
- A table with what `campaign_results` gives. Calls: people on the list, called, answered, cost, and the cost for each answered call. Work out the last one yourself, and leave it out if nobody answered or a figure is `null`. For a key-press survey also how many pressed a key. WhatsApp: people on the list, sent, delivered, read, replied, failed, cost. With fewer than ten people on the list, answer in at most two sentences and stop: no table, no earlier campaigns.
- At most two things to do next, each tied to a figure above. Leave this out if the figures suggest nothing.

## Rules

- Say whether a campaign is still running: its figures are not final.
- `null` means RoutePush could not count it. Say "not known", never zero, and pass on what the notes say is partial.
- Say which group a share belongs to, for example "of those who answered".
- With fewer than 100 answers, call the result a small sample.
- Speak of earlier campaigns only if the user asks for them or compares. Two campaigns with one person each can have reached the same person: say "one person each", never "both people".
- `people_by_key` counts each key over all questions of a survey together, and one person can count for two keys. With more than one question, do not show it as the answers to one of them.
- No tool counts the answers to a single question, or how many people finished. Say so. For a key-press survey, the Excel file under IVR Results in RoutePush has all keys of each call in their order.
- Report the figures as they are. Do not call a difference of a few points a trend.
- Never start, resume or repeat a campaign from here.
- No tool can write again only to those for whom a WhatsApp broadcast failed, or who did not read it: do not offer it. RoutePush has buttons for that: an owner or manager opens the broadcast (`see_it_at`) and finds them under "What next?".
- When you suggest another campaign, say that it goes only to people who agreed to get messages. Never suggest the whole contact list. Offer to prepare it only if it is for WhatsApp and the tool `create_campaign` is there: campaigns of calls are made in RoutePush itself.
- Answer in the language and the letters the user writes in: Telugu or Hindi typed in English letters gets the same back, in plain letters as people type it, without marks such as ā or ṭ. At most 100 words, a table or a draft not counted. Use plain words instead of the names of the tools, and give a name if the user asks for it.
