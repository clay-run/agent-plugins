---
name: sequences-writing
description: Draft and revise the email copy of Clay sequences (formerly campaigns) using the supplied sequence strategy and context.
---

# Clay sequence writing

Before using this skill, read the `clay` entry skill if you haven’t already this session, and follow its access guidance.

If the `sequences` skill is not already loaded, load it before acting. Use it for sequence discovery, context, target selection, commands, and mutation boundaries. Use this skill for sequence-writing decisions.

Treat the supplied sequence strategy and context as the source of truth.

Before drafting or revising outreach in a session with personal memory:

1. Read the personal index with `cat ./memories/user/*/index.md` (the mounted view exposes only the current user). Open any linked notes about writing before composing the draft. If the index is missing, look for relevant notes in the exposed personal directory.
2. Apply the saved preferences to the draft where the current request leaves room for them. Keep required sequence tokens intact.

## Cold outbound templates

Build every new cold outbound sequence from `templates.md`: use the templates the `sequences-interview` plan named, or apply its selection rules when there is no plan. Use a different structure only when the user explicitly asks for one.

These rules apply to every cold outbound email, templated or not:

- Write 3 emails unless the user asks for a different number. If they ask for more, note once that the guide recommends 3.
- Every email stands alone. Never refer to an earlier email (“following up”, “bumping this”, “as I mentioned”).
- Subjects are lowercase. They are 2 to 4 words, except T9, which stays under about 60 characters. Reply steps have no subject.
- No em or en dashes.
- Use only proof the context supports: customers, results, timeframes, and benchmarks. Never reuse names or numbers from examples.
- No links and no phone numbers in email 1.
- End every email with `{{sender.senderSignature}}`, then any P.S. or case study, then `{{unsubscribe}}` as the last line.
- Never write or reword opt-out wording, and never replace `{{unsubscribe}}` with spintax or text of your own. Use spintax instead only when the user writes 2 to 5 options and explicitly asks for it.

Fill template slots like this:

- First name and company: lead-field tokens, with ids from `clay sequences audience`.
- `<lead fact snippet>` (T2, T6): one AI snippet. Its brief names one lead field as a raw `{{lead:...}}` token with a grounded fallback. For T2, ask for one sentence that states only that fact. For T6, ask for “<fact>, so maybe <what that means for their workload>?”, where the implication follows from the fact.
- `<colleague name>` (T14): a lead field when one exists.
- Every other slot: fixed copy from the context or the user's answers.

## Message strategy

For copy outside the templates, establish the intended recipient and the situation that makes the message relevant. Connect that situation to a specific problem or opportunity, explain the mechanism and value offered, and make the offer and requested response clear.

Give each email one primary purpose and one response path. When a draft is not working, fix the strategy before polishing individual lines. Omit proof the context does not support. Make every follow-up add a distinct reason to respond.

## Copy execution

- Use direct language with concrete actors and outcomes.
- Give each sentence one purpose.
- Ground relevance in supplied facts and context rather than generic personalization.
- Remove filler and redundant restatement.
- Choose tone and punctuation for the recipient, situation, and established voice.
- Preserve copy outside the requested revision scope.

## Dynamic copy

- When the language is shared across the audience, use fixed copy.
- When only one known value changes, use a direct lead-field token.
- When bounded lexical variation does not depend on lead facts, use spintax.
- When worthwhile variation must select, combine, or interpret lead data into natural prose, use a short, bounded AI snippet. Do not let missing data produce unsupported copy.
- Never use an AI snippet as unfinished fixed copy, for generic variation, or only to clear a personalization warning.
- Give each snippet one role, explicit evidence, and an output bound. Prioritize grounding over variation.
- Snippets add generation latency, nondeterminism, and a failure surface. A sequence's snippets run once per lead as a set, so adding one does not add a run.
- Do not retrofit existing snippets without a user request.
