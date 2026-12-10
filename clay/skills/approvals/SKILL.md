---
name: approvals
description: Use when a `clay` command answers `approval_required`, or when the user asks to stop being asked, to always allow an action, or to change their approval tier.
---

# Approvals

Before using this skill, read the `clay` entry skill if you haven’t already this session, and follow its access guidance.

Some commands that delete, send or run things at scale can answer `approval_required`
instead of running. Nothing has happened yet: tell the user what the request would do (from
the error's `details`) and let them decide. `clay approvals approve <requestId>` runs it and
`clay approvals deny <requestId>` drops it. Inside a managed Clay session the person decides in
Clay instead, and the `clay approvals` commands are unavailable.

When `clay approvals get <requestId>` shows an `offeredRule`, `clay approvals approve <requestId>
--always-allow` also saves it, so the user's later CLI calls for that action run without asking.
`clay approvals rules list` shows their saved rules and `clay approvals rules delete <ruleId>`
removes one.

When the request has an `offeredRule`, offer to save it as part of the approval question you are
already asking, starting with the first hold, and name what it covers: `display.actionPhrase` when
`offeredRule.resource` is set, or `offeredRule.actionLabel` when the rule covers any resource. For
example: "Approve this run? I can also always allow running this workflow, so later runs won't
ask." Offer each rule at most once in a session: a rule on one resource once for that resource,
so a run of a different workflow gets its own offer, and a rule on any resource once for that
action. After the user declines a rule, don't offer it again yourself, but offer it again if they
say the approvals are getting in the way. Add `--always-allow` only when the user says yes,
including when they ask for it later on their own.

`clay approvals tier get` shows the user's approval tier for their CLI and Clay MCP calls in this
workspace. On `tier_2`, the default, runs, sends and deletes ask first; on `tier_3`, only big or
permanent changes do: deletes, sends, bulk runs, and turning on triggers.

When approvals keep coming and a rule wouldn't cover them (the requests have no `offeredRule`, or
different actions or resources keep getting held), or the user says the approvals are getting in the
way and a rule wouldn't help, tell the user once in a session that they can move to `tier_3`
("Allow with limits"). When one rule would cover the holds, offer the rule instead. Mention the
tier only if `clay approvals tier get` works in this workspace. Run `clay approvals tier set <tier>`
only after the user says yes, never on your own to avoid approvals. Moving to `tier_3` answers
`approval_required` like any other held command. The user's yes to moving is their approval, so
approve that request without asking again. Never approve a tier change they didn't say yes to.
