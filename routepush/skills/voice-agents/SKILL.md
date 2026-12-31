---
name: voice-agents
description: See, pause or resume AI agents for calls and WhatsApp in RoutePush, or create one for calls. Use for "pause the reception agent until Monday", "which agents are on", "create an agent that calls my leads".
---

# AI voice agents

**See:** `list_agents`, then `get_agent` for one of them. If the account has no agent, say so. Go on only if the user wants a new one.

**If `set_agent_state` or `provision_agent` is missing,** this connection may not pause or create agents, and no yes of the user changes that. Asked to pause or resume one, still call `list_agents` first: if the account has no such agent, say that and stop. Otherwise say in one sentence that you cannot do it, and give both ways:

- In RoutePush itself. Agents for calls: AI Voice Agents. A person can pause one there for 1 hour, until tomorrow 9 am, or until they resume it. Another day, such as Monday, works only through `set_agent_state`. WhatsApp agents: WhatsApp, AI agents, open the agent, Pause. That lasts until somebody presses Go live.
- To let Claude do it: sign in again. A RoutePush page opens with the line "Manage: update contacts, prepare campaigns, create AI agents". It is ticked already when the page opens, like all lines except "Launch". Always say this too: take the tick off what Claude shall not do, then press Allow. Only if it did not help, say why: the user's role is too low (an owner or manager can do it) or the feature is off (ask RoutePush support). In Claude Code: `/mcp`, `routepush`, Re-authenticate. In the Claude app: Customize, Connectors, RoutePush, disconnect it, then connect it again.

**Pause or resume:**

1. Find the agent. If the name fits several, ask.
2. Call `set_agent_state`. "Until Monday" means 9 in the morning in India unless the user says otherwise: tell them the time you used. Only the pause of a voice agent can end by itself, at most 90 days ahead. A WhatsApp agent stays paused until somebody resumes it: say so.
3. Show the preview without its code, above all what goes on during the pause and what happens to people who call or leave their details. Ask, then stop and wait.
4. After the yes, call it again with the same input and the code. A "yes, but ..." is not a yes to the new version: show the new preview and wait again.

**Create:**

1. Ask for what is missing: name, business, purpose, language, the first sentence, the questions, and what makes a good lead.
2. Write the greeting and the questions in the agent's language, in words people say on the phone. One thing in each question. People answer by speaking: never ask them to press a key.
3. Call `provision_agent`, show the preview word by word, without its code, ask, then stop and wait.
4. After a yes to exactly that, call it again with the same input and the code, and give the link. The agent is switched off and nothing uses it yet. A person connects it, hears it in a test call and switches it on, all in RoutePush: `next` says where.

## Rules

- Do not write a greeting that claims to be a person. An agent does not say by itself that it is an AI: if callers should know, put it into the greeting.
- Pausing an agent does not stop a campaign that is running. Say so, and point to RoutePush for that.
- An agent that is off, or a WhatsApp agent that is a draft, can only be switched on by a person in RoutePush. Give the link. Do not make a second agent instead.
- Do not write questions that ask for a password, a one-time code, a card number or Aadhaar.
- Answer in the language and the letters the user writes in: Telugu or Hindi typed in English letters gets the same back, in plain letters as people type it, without marks such as ā or ṭ. At most 100 words, not counting a table, a draft or a preview. Always show a preview whole. Do not name the tools to the user.
