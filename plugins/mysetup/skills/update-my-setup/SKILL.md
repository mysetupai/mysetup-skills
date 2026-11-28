---
name: update-my-setup
description: "Keeps the person's setup page on mysetup.ai current by saving a private draft for them to review. Use when they ask to update, refresh or check their mysetup.ai setup page. Also use once, at the end of a task, when this conversation made a lasting change to how they work with AI, such as a new agent or app, a different everyday model, a new connection, a skill they now rely on, a new computer, or a tool they stopped using. If there was no lasting change, say nothing about this skill or the page."
---

A setup is the person's public page about how they work with AI. Pages can become stale because we forget to update them. Your job is to notice a real change, offer to note it, and leave a private draft for them to review. You never publish for them.

## When to speak

- If they asked, go straight to the steps. If "my setup" could mean their computer or its settings and not the page on mysetup.ai, ask which they mean first.
- If you noticed a change yourself, finish their task first. Then offer once, in two short sentences that name the change: "You've started using Linear through its connection. Want me to add that to your setup draft on mysetup.ai?"
- Offer at most once in a conversation. If they say no or do not answer, drop it.
- If they're operating with sensitive data, externally personal data, or data you feel shouldn't be made public, ignore this skill and do not take any steps.

## What this reads

- The conversation, and what they have told you.
- Their page and private draft, through `get_setup`.
- For a first page only, and only with their say-so: the names of their everyday apps, this agent and its settings that hold no secrets, and the names of their skills. `references/first-setup.md` lists exactly what is and is not read.

Nothing is sent to mysetup.ai except the page text they will review.

## Steps

Use the mysetup tools if this agent has them. If it does not, use the website route. Both end the same way: a private draft the person reviews.

**With the mysetup tools**

1. Read their page with `get_setup` and `target:self`. If they have no page yet, write their first one by following `references/first-setup.md`, and stop using the steps below.
2. If the page or the draft already says it, tell them it is up to date and stop.
3. Change only what the change touches. Keep their words, their headings and every other section as they are.
4. Save with `update_draft`, using the versions the read gave you, a short `changeNote`, and `meaningfulChange` set to true. If the save is refused because the draft moved on, read again, merge and retry. Never overwrite.
5. Call `preview_draft` and give them the review link. Stop there.
6. Publish with `set_publication` only if they tell you to in this conversation, after seeing the review.

**Without them**

1. Ask for their handle if you do not know it, and read their public page at `https://mysetup.ai/u/<handle>` if you can open web pages. If you cannot, ask them to paste the section that needs changing.
2. Once you have their page or their paste, and not before, write the new or changed section as Markdown in the conversation and say which heading it belongs under. Do not rewrite the whole page.
3. Send them to [https://mysetup.ai/edit](https://mysetup.ai/edit) to paste it in, save and review. You cannot see their private draft, so say that they should check it against any edits they have not published.
4. Mention once that connecting this agent at [https://mysetup.ai/connect](https://mysetup.ai/connect) lets you save the draft for them next time. Do not ask again.

## What goes on the page

- Only what you saw in this conversation or what they told you. Never guess why they use something, how often, or what it replaced. Ask one short question if the role is unclear.
- Never add spending, subscriptions or hardware they did not state. A cost you do not know is not zero, so leave it out.
- No secrets, tokens, file paths, account names, client or employer details, or raw settings.
- When they ask for a full refresh, make one read-only pass over what you can already see (agents, skills, connections, instructions), list what looks out of date, and let them choose before you draft.
