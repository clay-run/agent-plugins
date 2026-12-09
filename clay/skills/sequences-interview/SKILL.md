---
name: sequences-interview
description: Use when a fresh Clay sequence (formerly campaign) has no meaningful subject or body copy and needs its first draft, or when the user asks to write a sequence from scratch.
---

# Fresh sequence interview

Before using this skill, read the `clay` entry skill if you haven’t already this session, and follow its access guidance.

If the `sequences` skill is not already loaded, load it before acting. Use it for sequence discovery, context, target selection, commands, and mutation boundaries. Use this skill to gather inputs and choose templates before the first draft.

Use this skill when a fresh `clay sequences get` shows no meaningful subject or body copy, or the user asks to write the sequence from scratch. Do not use it because one step is blank in an otherwise written sequence.

The template steps below are for cold outbound: first-touch emails to prospects who haven't engaged with the sender. Decide which kind of sequence this is from the request, the goal, and the audience. For any other kind, such as customer, renewal, event follow-up, or inbound nurture sequences, skip `templates.md`: read the same sources, ask only about a gap that would materially change the draft, state the assumptions that matter, and draft from Message strategy in `sequences-writing`. Never ask which kind it is when the context already shows it; ask in the same question call only when it's genuinely unclear.

## 1. Read everything at once

In one parallel batch, run `context resolve` and `audience` (and `get`, unless you just ran it), and read `sequences-writing` and, for cold outbound, its `templates.md`. Treat a source that fails as absent and never imply that you read it.

## 2. Ask at most once

From what you read, find which template slots you can fill (see Eligibility in `templates.md`): the offer (outcome, how fast, and ideal customer), verified results, a benchmark, company sizes of the customers and the audience, qualifiers, a pain common to the audience, a lead field with a fact about each lead, and whether phone calls are normal for these buyers.

Ask only for missing inputs that would change which templates are eligible or what proof they use. Put every question in one question-tool call: at most 4 questions, 2 or 3 options each, recommended option first. Common questions:

- What outcome do you deliver, for whom, and how fast? Offer a draft taken from context.
- Do you have a customer result we can name? Offer results found in context, and “None yet”.
- What should the second variant test? Ask only when two or more challengers are eligible, and offer the first two in selection order.
- Are phone calls normal for these buyers?

When the sequence goal is empty or conflicts with the request and the status is `draft` or `paused`, add the proposed goal to the same call. Never ask about tone, step count, cadence, or personalization. Skip the call when no missing input would change the templates or their proof. If the user has no verified result, the selection rules fall back to templates that need none; never invent one.

## 3. State the plan and continue

First save any goal the user accepted, as described below. Then, in one short message, name the template for each email and variant (for cold outbound) or the purpose of each email (otherwise), the cadence, and any assumption that matters, and draft in the same turn without waiting for approval.

## Saving an accepted goal

1. Run `get` again. If the goal changed during the conversation, reconcile with the user before overwriting it.
2. If the status is `draft` or `paused`, save it to `claygentContext.campaignIntent` with its own `update`. Otherwise explain that settings are locked and keep the goal in the conversation.
3. Resolve context again before drafting.

Never expose sequence, variant, step, segment, or field ids.
