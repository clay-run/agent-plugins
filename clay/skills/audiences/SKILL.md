---
name: audiences
description: Clay Audiences — the workspace's own people, companies, and deals (contacts, leads, accounts, customers). Use for questions about these records, including counts, fill rates, lookups ("how many people have a phone?"), saved segments, and field definitions. Also deal and pipeline questions like largest opportunities, biggest pipeline items, recent wins, closed-won, deal stage, and ACV. Also Data hub enrichment configuration, audience assignments, and parity checks. Also the calls and meetings synced onto those records, such as Gong recordings, and which accounts discussed a topic on their calls.
---

# Clay Audiences

Before using this skill, read the `clay` entry skill if you haven’t already this session, and follow its access guidance.

Audiences is Clay's CRM-shaped store of **people** and **companies** (plus deal
records). An **audience** — also called a saved segment — is a named filter over
one entity type. Nothing is copied into it: it selects records live, so its
membership changes as records change.

For research, meeting prep and check-ins about a specific existing account,
follow the source selection guidance in `clay`. Use Audiences when its records
or activities can supply the requested evidence. Stop when you have enough.

**Audiences is the default home for the workspace's own people and companies.**
For other requests about the workspace’s own people, companies or deals with
no surface named, start in Audiences. Use Search for net-new prospects.

For Salesforce account ownership, use `clay reps accounts find-owner "<name or Salesforce ID>"` when available. Resolve a named rep before filtering companies by `sfdc_owner_id`; resolve the ID on a company record when asked who owns it. If several people match, ask which one the rep means. Clay workspace membership and CRM ownership are separate directories.

When a rep needs evidence of assigned deal roles, including for a meeting brief, use the Reps role lookup if available and in scope: resolve the company record ID and run `clay reps accounts deal-contact-roles <accountRecordId>`. Use the matching deal’s recorded assignments when describing its stakeholders. Calls and emails can explain what those people have done.

When using opportunity history for executive meeting prep, read the relevant opportunities together. When an earlier deal explains the current conversation, give its outcome alongside the current deal’s stage and amount in one sentence. Build the meeting ask from the current opportunity’s recorded next step and recent customer commitments. Preserve the action and named participant: if that person is absent, ask the attendees to arrange or support the follow-up with them. When the record gives no next step or sponsor, label your recommendation as a proposal and leave commitment unconfirmed.

Read this before any audiences work. Supporting references:

- [Export a saved people or company segment to CSV](exports.md).
- `answering-data-questions.md` — **read this first for any request to count,
  find, or filter existing records.** Before filtering a categorical field, call
  `fields list-values` as described there. Also covers field coverage and when
  to enrich.
- `queries.md` — **read before searching or counting records. Prefer `--query`,
  including activity and signal criteria, even when the task will later save an audience.** Audiences DSL grammar,
  relationship semantics, data or date filters, and server-side sorting for
  top-N questions.
- `filters.md` — writing the filter AST to create/update a saved audience, or
  validate that saved filter. Use it for record searches only when DSL cannot express the criteria.
- `frontend-ast-filters.md` — supported AST segment-editor fields, operators, and collection
  shapes. Consult when choosing a saved filter; backend search support is broader.
- `custom_objects.md` — **deals / opportunities.** Read it before anything that
  touches them, including vague rankings such as "largest opportunities",
  "biggest things in our pipeline", or "recent wins", and GTM phrasings:
  closed-won, closed-lost, open pipeline, deal stage, deal size / ACV / ARR,
  close date, forecast, win rate,
  renewal, expansion, churn, "our customers". Deals are read-only. Use the DSL
  `opportunities` root for deal counts and IDs; use people/company roots when
  the requested results are contacts/accounts associated with those deals.
- The `workflows` skill’s [enrichments.md](../workflows/enrichments.md) — **read for Data hub enrichment inspection, parity checks, and reuse across
  segments.** Maps native assignments, provider order, mappings, overwrite rules, schedules,
  and budgets to the workflow CLI; separates inspection from edits and execution.
- The `workflows` skill's `audiences.md` — writing values onto records (the
  `upsert-audiences-record` action) and triggering a workflow off an audience.

**Act on this audience** — use `records search --query` for DSL matches and their fields, or `records search-ids --audience-id` for saved segment membership. When
`routines` is an available CLI command, run a routine over them (see the `routines`
skill). Ongoing automation (fire when membership
changes) is the `workflows` skill's `audiences.md` (`audience_segment` trigger).

## One entity type, three spellings

The same entity types are named differently depending on where you are. Get this
mapping right up front — it is the most common source of wasted round trips.

| CLI `--entity-type` | Filter AST / action `entityType` | Filter `dataPath` root        |
| ------------------- | -------------------------------- | ----------------------------- |
| `people`            | `CONTACT`                        | `contact_entity_field_values` |
| `companies`         | `ACCOUNT`                        | `account_entity_field_values` |
| `deals`             | `CUSTOM` (Opportunity)           | `opportunity`                 |

Supported `--entity-type` values by command (all under `clay audiences`):

| Commands                                                                                         | Accepted values                | Deals support                                              |
| ------------------------------------------------------------------------------------------------ | ------------------------------ | ---------------------------------------------------------- |
| `records get`, `records search-ids`, `records search-count`, `fields list`, `fields list-values` | `people`, `companies`, `deals` | Supported; deal searches with this flag must be unfiltered |
| `list`, `create`                                                                                 | `people`, `companies`          | Not supported; saved audiences target people or companies  |
| `records write`                                                                                  | `people`, `companies`          | Not supported                                              |
| `fields create`, `fields update`, `fields delete`, `fields segments`                             | `people`, `companies`          | Not supported                                              |
| `signals list --entity-id`                                                                       | `people`, `companies`          | Not supported                                              |

Use these exact plural values: `person`, `company`, and `deal` are invalid.
Commands not listed above do not take `--entity-type`; segment-scoped commands
use the saved audience's type. CLI output can also carry `entityType: "deals"`.
For filtered deal searches, omit `--entity-type` and use `--query` with the DSL
`opportunities` root; read `custom_objects.md` first.

Workflow **triggers** use the middle spelling: an `audience_segment` trigger's
`segmentId` is the audience id from `clay audiences list`, and its `entityType`
is `CONTACT` / `ACCOUNT`, not `people` / `companies`.

## Audiences (saved segments)

Prefer dynamic segments: saved audience filters whose membership updates as
records start or stop matching the criteria. Use the user’s request and
conversation context to determine the filter. Use a fixed cohort with hard coded
matching values only when explicitly requested. Read `filters.md` before building
the filter, including saved-segment compatibility restrictions.

```bash
clay audiences list --entity-type people          # id, name, description, entityType (no filter); 50/page, pass back .cursor
clay audiences get <audienceId>                   # same, plus the full filter AST
clay audiences create --entity-type people --name "Missing emails" --filter ./filter.json
clay audiences update <audienceId> --name "…" --description "…" --filter ./filter.json
clay audiences archive <audienceId>               # soft delete, idempotent; records untouched
```

- `create` and `update` take `--filter` as inline JSON, **a file path, or `-` for
  stdin**. Use a file or stdin for anything non-trivial — inline JSON in a shell
  triggers an approval prompt and invites quoting mistakes.
- `update` replaces the whole filter; there is no partial merge, and entity type
  is immutable after creation. Omitted flags are left alone.
- `get` returns an id-free filter. Inspect it for unsupported clauses
  before using it to clone an audience; see `filters.md`.
- `archive`, `fields delete`, and `records write` may answer `approval_required`. Present the
  request for the user's decision rather than retrying; approving runs it.

### Choosing a segment

When the work needs a saved segment and none is identified — no open `audience`
surface, an entity-wide view, or a name that matches zero or several segments —
look before you ask:

1. Use `clay audiences list --entity-type <type>` to get all segments.
2. If exactly one segment plausibly fits the request, use it and say which.
3. Otherwise ask once with your ask-user tool (`AskUserQuestion`; `askUser`
   inside the Clay app): the 2–3 segments that best fit the request as
   `choices` — `value` = segment id, `label` = segment name, `description` = its
   description (or what it contains when it has none) — best match first. When
   the user is on an entity-wide view, also offer "All <entity> in this view".
   Add `{ type: "text" }` so they can name another segment.

Never ask for a segment name with only a text box. If none of the segments fit
the request, say so and ask whether they want to create a new segment. If no
segments of that type exist, don't offer one; offer the entity-wide scope or
creating a segment instead.

## Fields

Field IDs identify fields within an entity type. Pass `--entity-type` to list its fields.

```bash
clay audiences fields list --entity-type people                       # every field: id, name, dataType, fieldType, hidden
clay audiences fields list --entity-type people --filter id=email     # narrow by id (repeatable, comma-separated)
clay audiences fields list --entity-type people --include-system      # system fields, hidden by default
clay audiences fields create --entity-type people --name "Lead score" --data-type number
clay audiences fields update <fieldId> --entity-type people --hidden true
clay audiences fields delete <fieldId> --entity-type people
clay audiences fields segments <fieldId> --entity-type people         # audiences whose filter references the field
clay audiences fields list --entity-type deals                        # deal field definitions
clay audiences fields list-values title --entity-type people          # distinct values and counts
```

- **Run `fields list` once and save it** (`> /tmp/people-fields.json`), then slice
  it with `jq`. Re-running it to grep, head, and parse the same output three
  different ways is pure latency.
- `fields list` returns the workspace record-field catalog (system fields
  excluded) — use those ids for `upsert-audiences-record`.
- **Names are not ids.** Account "company name" is `org_name`. Never guess an id
  from a display name.
- **Discover categorical values before filtering.** Use `fields list-values`
  instead of guessing labels. See `answering-data-questions.md`
  for value discovery and high-cardinality guidance.
- If `fields create` reports a field limit, stop retrying and tell the user which
  entity and field types have reached the limit. Use the field list to suggest
  an existing field only if its purpose and data type fit. Alternatively, offer
  to help review fields of the affected types that the user may no longer need.
  Wait for the user to choose before reusing, changing, or deleting a field.
- Field names must be unique within the entity type, ignoring case. Use the
  returned `id` after a successful create.
- Before `update --data-type` or `delete`, run `fields segments <fieldId>`: a
  delete rewrites saved filters with those clauses **removed**, changing what
  those audiences match. Empty `data` means no saved audience filter references
  the field. It may still hold values or be used by a workflow or sync.
- Default and system fields reject `--name` and `--data-type` changes and cannot
  be deleted; `--hidden`, `--order`, and `--description` still work.

### Default field ids

Present in every workspace, so you can write a filter against these without
listing fields first:

- **people** — `name`, `first_name`, `last_name`, `email`, `linkedin_url`,
  `phone`, `title`
- **companies** — `org_name`, `domain`, `headquarters_location`, `linkedin_url`,
  `sfdc_owner_id`, `technographics`
- **deals** — see `custom_objects.md`

Anything else is workspace-defined — get its id from `fields list`.

## Records

When someone asks for a field on a record identified by email, domain, or another
field value, use `records search --query` to filter and read the fields in one call. Each person, company, or deal in `.data` has a
`recordId` and a `fields` array of `{id, name, value, type}` objects. Select by field ID because display names can repeat.
For example, `jq '.data[].fields[] | select(.id == "email") | .value'` reads the email values.
Use `search-ids` when only IDs are needed and
`records get` when the IDs are already known.

```bash
clay audiences records search --query 'select from people where email = "alex@example.com"'
clay audiences records search-count --audience-id <id>       # count a saved audience server-side
clay audiences records search-ids --audience-id <id>         # matching ids, --limit per page + .cursor
clay audiences records get --entity-type people --ids 1,2,3  # field values, max 100 ids
```

Scope for `search-ids` and `search-count` (`--query`, `--audience-id`, and `--filter` are
mutually exclusive):

- no scope flag → every record of the required `--entity-type`
- `--query <dsl>` → preferred for ad-hoc searches; omit `--entity-type`
  (combining them is an error). Use `count from ...` for `search-count` and
  `select from ...` for `search-ids`. Read `queries.md` before constructing the query
- `--audience-id <id>` → a saved audience's records. The ID supplies the entity
  type. Pass `--entity-type` when known to save a lookup on each page.
- `--filter <json|file|->` → AST fallback for unsupported DSL constructs. Pass
  `--entity-type` with the filter. The frontend renders a subset of the filters the backend supports.

Add `--archived` to either to search archived records instead of live ones.

**Use `search-count` for "how many".** It counts server-side without fetching
every ID. A field's `is_not_null` query (or `NotEmpty` AST filter) checks coverage
when relying on unfamiliar data or proposing an enrichment. See
`answering-data-questions.md`.

**For top-N records and their fields**, use `records search` with
`order by <field> desc limit N` in the DSL to rank and bound results server-side.
Before ranking, check the field's `dataType` with `fields list`: numeric questions
require a number or currency field, not numeric-looking text. If the type is
wrong, recommend fixing the Audiences field type before ranking; do not change
it without approval. Sorting supports one same-entity text, number (including
currency), or date field. Missing values come last. A DSL `limit N` caps results across pages.
With `records search`, pass the returned cursor to `--cursor` with the same DSL until `.cursor` is null. To count the same scope,
use `count from ... where ...` without `order by` or `limit`. Read `queries.md`
for grammar, field discovery, limits, and examples.

For filtered deal counts and IDs, use `--query` with the `opportunities` root.
`--entity-type deals` without a query still covers the whole population; combining
it with `--audience-id` or a non-empty `--filter` is a validation error.
The `activities` root supports counts; activity IDs are strings and cannot use
`search-ids`' numeric pagination. See `queries.md` and `custom_objects.md`.

For saved-audience or AST searches that need fields, pass the IDs from
`search-ids` to `records get --ids` in batches of
100 for field values, keyed by field id (unset fields may be omitted). Combine
known IDs into batches and reuse hydrated records across overlapping scopes. Records
not found are omitted rather than erroring. To size a scope, use `search-count`,
not a paging loop over `search-ids`.

### Write records

For one-off changes to people or companies, see [Write records](./write-records.md) for lookup rules, write modes, single-record and batch CLI examples, and how to verify delivery. When building or editing a workflow that saves records, add or reuse a Write to Audiences node.

### Search companies by what was said on calls

```bash
clay audiences records search-calls --query 'raised pricing objections' --limit 10
```

Use this when the question is about what was discussed on Gong calls: "which accounts
raised pricing objections?", "who asked about SOC 2?". It searches call summaries and
transcripts by meaning, so describe what was said rather than listing keywords. It
returns company records in the `records get` shape, ranked by best-matching call, with
`totalMatched` across pages. It returns companies only, not the calls, so answer with the
accounts and do not quote what was said.

Narrow with `--audience-id`, or intersect the returned `recordId`s with a `search-ids`
query for structured conditions. A workspace whose Gong calls are not indexed gets
`auth_forbidden`; tell the user call transcript search is not enabled there rather than
falling back to reading call titles as if they were transcripts.

### Budget the walk before you start it

`search-count` first, then decide whether a full walk is needed. Searches and
record fetches share the workspace's Audiences budget:

- **ids** — `search-ids` pages at `--limit` ids per call (default 50, max 10,000).
  Size it from the count: aim for about 10 calls.
- **field values** — `records search --query` returns up to 300 matching rows per page.
  For known IDs, `records get` takes up to 100 ids per call. Batch known ids
  to reduce requests and fetch only the records needed to answer the question.

When that does not fit your data size, **narrow the scope instead of grinding through it**:
tighten the filter — a shorter date window is usually the biggest
win, then a single stage, owner, or segment — or read one page and label the answer
a sample of that scope. Never start an unbounded paging loop and hope it lands: it
spends the workspace's budget and the user gets a stalled turn instead of an answer.

## Segment activities

Use `clay audiences activities` when the user asks what happened inside a saved
segment, such as recent email or call activity, campaign touches, source mix, or
activity volume over a period.

```bash
clay audiences activities list --segment-id audseg_abc --since 2026-08-01 --until 2026-08-20 --activity-types call
clay audiences activities summary --segment-id audseg_abc --since 2026-08-01 --until 2026-08-20 --activity-types call --sources CLAY_SEQUENCER
```

- Use `activities list` for the raw activity feed. It returns cursor-paginated
  events for records in the segment.
- Event `data` contains source-specific fields when available. The 1 MiB page cap
  may return fewer events than requested. Follow each cursor until none remains
  to retrieve all events. An event with `truncated: true` contains partial data;
  lowering `--limit` does not recover its omitted content.
- For distinct-record coverage, read `queries.md` and use `--query` with
  `activities.exists(...)`. Before saving criteria as an audience, follow
  [Saved segment restrictions](filters.md#saved-segment-restrictions); activity
  search predicates are not automatically supported saved filters. `eventId` is
  opaque and must not be parsed for record ids.
- Use `activities summary` for grouped counts by activity type and source when
  the user asks for totals, trends, or a quick breakdown instead of individual
  events.
- Bound activity reads to the requested time window and activity types. These
  queries can take a few seconds on large segments, so prefer one targeted
  request over repeated exploratory calls.
- It is okay to page through `activities list` with each returned cursor when the
  user needs the full bounded result set. Continuation requests pass only
  `--cursor` and optional `--limit`; do not repeat time, activity-type, or source
  filters with a cursor. Do not loop for freshness or repeatedly rerun broad
  activity queries without narrowing the request.
- Common prompts: "show recent calls for this segment", "summarize email activity
  since last week", "which sources drove activity for this audience?", "sample the
  latest campaign activity before I run a workflow".

### Call search

- For cross-call questions, use `activities search --activity-types call --query`.
  It searches Gong call summaries and transcript passages, ranked by relevance.
  To restrict search by record, segment, or date, first use `activities list` with
  those filters and `--activity-types call --sources GONG`. Follow pagination, then
  pass the returned eventIds unchanged to `--activity-ids` (up to 1,000). Omitting
  this flag searches across the workspace. For a specific existing account,
  search only within its call IDs. If no calls match the list filters,
  stop this call search rather than searching without IDs.
  Returned `recordIds` are company IDs.
  If `truncated` is true, lower-ranked calls exceeded the 1 MiB response cap;
  narrow the query or activity IDs to explore further.
  Matches have no speaker names. Fetch a call's details when attribution or more
  context matters. Email is not searchable; read it with `activities list`.

- When someone asks which calls mentioned a topic or where it came up, collect
  the individual calls. Check the matching passages for evidence of the topic,
  deduplicate by event ID, and list each verified call's date and title under
  its account. A short summary can precede the list. If results hit the requested
  limit, raise it (up to 200); if still capped or truncated, search smaller sets
  of activity IDs.
- For a call inventory about a named product, person, or phrase, ranked passages
  are a starting point. For the accounts found, page through their call histories
  with `activities list --entity-type companies --entity-ids … --activity-types call --sources GONG`.
  Check each summary and, wherever the summary does not settle it, use
  `activities get <eventId>` to check the transcript for the mention. A brief
  aside may never surface in the top passages. If coverage is partial, give the
  verified list and describe its scope before assigning a total.

## Signals

Signals write activities onto records.

A **signal** on an audience — a watch for job changes, new hires, funding news,
job postings — stores each captured event as an **activity attached to the
person or company entity**, not as a row anywhere.

### Decide whether "signals" means triggers or captured events

Users often call both the watch and each occurrence it captures a "signal". Do
not decide from the noun or signal type alone. Use the session context to form a
likely interpretation, but **do not silently guess**. If the user's wording does
not explicitly distinguish the two, ascertain their intent with a short,
plain-language question before calling either surface: "Do you mean how many
JobPost watches are configured, or how many JobPost events were captured?" You
may say which reading seems more likely from the conversation, but contextual
likelihood is not confirmation. An explicit earlier statement about triggers or
events does count as confirmation.

- Use `clay signals` for **trigger definitions** when the conversation is at the
  inventory or configuration level: listing, creating, updating, pausing,
  resuming, scheduling, checking run status, or choosing a destination. In that
  context, "how many JobPost signals do I have?" means count JobPost trigger
  definitions.
- Use `clay audiences signals` for **captured events** when the conversation is
  about results or history: what happened, detections over a period, affected
  records, an audience/segment, or a trigger's output. In particular, once the
  session is focused on one specific trigger, the same question — "how many
  JobPost signals do I have?" — usually means how many events that trigger has
  captured, not how many trigger definitions exist. Resolve its underlying
  `signal.id` with `clay signals get` when needed, then narrow
  `clay audiences signals summary` with `--signal-ids`.
- After the user confirms captured events, reuse the record or audience/segment
  and time scope already established in the session. If any required scope is
  still missing, ask for it rather than inventing one.

Once the intended meaning is clear:

- **Signal questions should use signal-specific surfaces.** Do not use
  `clay audiences activities` commands to answer signal-event questions; those
  commands read activity rows and can miss signal-specific event detail.
- **Read captured events by record or segment.** `clay audiences signals list`
  returns the full event history for one person or company with `--entity-id`,
  or full payloads across a saved segment with `--segment-id`. The
  `signals summary` command groups a segment's counts by signal id and type.
- **Find matching records with DSL.** Use `records search --query` for fields, `search-ids` for IDs, or `search-count` for counts
  with `signals.<type>.exists(...)` — see `queries.md`. To save those criteria as
  an audience, see `filters.md`, "Filter by signal activity".
- Check captured history through those event relationships. An empty trigger
  inventory (`clay signals list`) or `signal_summary` field does not prove that
  no events exist.
- For which signals exist, what one watches, and why one is not producing
  events, see the `signals` skill — that is where to start for "is this
  audience's signal firing?"

```bash
clay audiences signals list --entity-id 123 --entity-type people --since 2026-08-01
clay audiences signals list --segment-id audseg_abc --since 2026-08-01 --until 2026-08-20 --signal-types JobPost,News
clay audiences signals summary --segment-id audseg_abc --since 2026-08-01 --signal-types JobPost --signal-ids sig_abc
```

- Use `signals list --entity-id` when the user names one record. Pass the numeric
  id from `clay audiences records search-ids`, its `--entity-type`, and an
  explicit `--since` (and optional `--until`). It returns that record's events newest first;
  continuation calls repeat `--entity-id` and `--entity-type` with the returned
  `--cursor`, without time filters.
- Honor a date range the rep supplies. For an open-ended question, if a recent
  window has no relevant events, extend the search back through the preceding
  year before answering. Keep each request within the 365-day window limit and
  follow any cursors. Date older findings explicitly and say what period you
  checked for event types with no matches. For personnel changes, also check
  the associated people’s CRM records. Use `fields list --entity-type people`
  to map workspace field IDs to labels such as employment history, description,
  or notes. Scope the people query to the company and find records where any
  relevant field `is_not_null`. Page through those IDs and use `records get`
  in batches of up to 100 to read the names and field values. If filtering a
  field is unsupported, read the scoped people in batches and project those
  fields locally. A sample of empty notes cannot establish account-wide coverage.
  Report dated moves with their recorded destinations and distinguish CRM notes
  from captured job-change signals.
- Use `signals list --segment-id` when the event payloads across a saved segment
  matter. It returns one cursor page with `data`, timestamps, signal id and
  type, and matched-entity count.
- Use `signals summary` for totals and first/last activity times. A summary can
  cover multiple `--signal-types` and optionally narrow to underlying `sig_…`
  ids with `--signal-ids`.
- Segment-scoped first-page reads require `--since` and `--signal-types`; bound
  them with `--until` where possible. Their continuation calls repeat
  `--segment-id` but pass only `--cursor` and optional `--limit`, without
  repeating filters.
- `--since` (inclusive) and `--until` (exclusive) filter on `activityTime` —
  when the underlying event happened — not `emittedAt`, when the signal event
  was emitted.
- `--signal-ids` takes the underlying `signal.id` shown by `clay signals get`,
  not that command's `td_…` trigger definition id.

## Error codes

Every command prints JSON on stdout and a typed error envelope on stderr. Exit
codes: `0` ok, `2` validation, `3` auth, `4` rate-limit, `5` network, `6`
not-found. `3` on an audiences command usually means Audiences is not enabled for
the workspace — that is a workspace-config answer for the user, not something to
retry.

When a `clay audiences` query returns `plan_upgrade_required`, explain the plan
restriction. If the error’s `message` includes an upgrade URL, show it once, as
the last line of the reply (`Upgrade your plan now at: <url>`). Keep the URL intact, including its attribution. If the
error says to contact support or an account admin, lead with that path and still
add the upgrade line when the error supplies a link, so they can self-serve if
they prefer. If no link is supplied, relay the error’s guidance without
constructing a billing URL. Do not retry, recommend signing in again, or suggest
buying credits to unlock querying.
An `auth_forbidden` error saying Audiences is not enabled for the workspace is
different: a workspace admin must turn Audiences on, so do not present it as
requiring a paid upgrade.

`4` (`rate_limited`) means the workspace reached an Audiences rate limit.
Most Audiences requests share a workspace budget. `records get` has a separate
100,000-record allowance per workspace that replenishes at 100,000 records/hour,
charged by the number of IDs requested. Activity from another caller can affect when a retry succeeds.

Wait `details.retryAfter` seconds before retrying. If the retry is also rate
limited, follow its retry delay instead of repeatedly sending the request.
