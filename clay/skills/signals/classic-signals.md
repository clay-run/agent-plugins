# Classic signals

A classic signal is one not built in the signal guide: its `get` output has no `guide`. Read
this file in two cases:

- **The workspace has no guide** (`clay signals list | jq .signalGuide` is `false`). Every
  signal it creates is classic, so this file is how to create one.
- **You are editing a classic signal** in any workspace, for example one created before the
  workspace had the guide.

Never use this file to create a signal in a workspace with the guide. There, `create` builds
every signal in the guide and refuses one the guide cannot build. That refusal is the answer:
fix the request as `SKILL.md` describes, and do not look for another way to create the signal.

Everything in `SKILL.md` about types, their settings, vocabularies, topic intent, audiences,
pricing, and troubleshooting applies to classic signals too. This file covers only how they
differ.

## What a classic signal can watch

A classic signal watches either a **table view** or **audience segments**, and the keys inside
`--input` say which:

- **Table view:** `tableId`, `viewId`, and the type's identifier field.
- **Audiences:** `entityType` (`ACCOUNT` / `CONTACT`) and `segmentIds`, resolved by id as
  `SKILL.md` describes.

**A table-watching signal needs three ids, and only two have a command.** `clay tables list`
gives `tableId`, `clay tables columns list <tableId>` gives the `fieldId` for the identifier
field. There is no command for `viewId` — read it off the table's URL in the app, or off
`input.table.viewId` of an existing signal on the same table:

```bash
clay signals list | jq -r '.data[] | select(.input.table.id == "t_abc123") | .input.table.viewId'
```

**Check identifier coverage over the watched view, not the whole table.** `input.table.viewId`
narrows the watch to one view, so coverage has to be measured over that view. Read
`/tables-cli`.

## Creating a classic signal

**A created signal is Paused.** It neither runs nor spends until `clay signals resume <id>`.
That order is deliberate: read it back, confirm `input` is what you meant, then resume. Pass
`--activate` only when the watched set and its identifier coverage have already been checked,
because a check that has run cannot be taken back. `--budget-id` is ignored: only a guide signal
has a budget of its own.

**`--schedule` sets the cadence at create time.** Omitted, it takes that type's own default.
Price the signal first, as `SKILL.md` describes under **Two billing models**.

**Some types are created with a default filter.** Omitting `--filter` takes it, matching the
app — job change and promotion start at `confidence >= 90`, which is why a new signal can look
healthy and still emit less than expected. Passing `--filter` replaces the default rather than
adding to it.

**A table-watching signal writes its events into a table of its own**, separate from the table
it watches, and reports it as `destinationTable`. Pass `--destination-table <tableId>` to write
into an existing table instead; that table's existing rows are untouched. It cannot be the
watched table. A newly created one lands at the workspace root.

**A failed table-watching create leaves something behind, and recovery depends on where it failed.**
The destination is set up before the signal is validated, and nothing cleans either up.
Read the error to tell the two apart before retrying:

- **The signal was rejected** — an unknown view, a watched view over the monitoring limit, a
  rejected filter, missing permissions. No signal exists, so `clay signals list` shows nothing:
  it lists signals, not tables. Retrying makes a _second destination_, not a second signal.
  Find the leftover table first. Without `--destination-table` that is a new table named
  `<Type> Events from <watched table> (<date>)`, which `clay tables list` will show; with
  `--destination-table` the table you named is now carrying a source that feeds nothing. Remove
  either in the app.
- **The signal was created but the command still failed**, on reading it back. The signal
  exists and runs while the command exits non-zero, so here `clay signals list` does show it —
  check there before retrying, or you end up with two signals.

An audiences signal is created in a single step and has no destination table, so neither case
applies to one.

**A held `create` may already have made its destination table.** When a table-watching
`create` answers `approval_required`, present the request rather than rerunning it: a rerun
makes another table.

## The detected-event filter

**`--filter` and a type's own `filters` are two different things, and confusing them is the
main way a classic signal ends up watching for the wrong thing.**

- **`--filter`** decides which _detected_ events fire. One flag, the same on every type, and
  what `get` returns as `filter`. Only classic signals have one.
- **`filters`**, a key inside `--input` on the types that have one, is the search that decides
  what the signal looks for in the first place. It works the same as on a guide signal.

**Replacing a filter is how a signal quietly starts or stops emitting.** `update --filter`
replaces outright rather than merging, and `--clear-filter` removes it. Read the current one
first:

```bash
clay signals get td_abc123 | jq .filter
```

A `null` filter is unfiltered; a missing filter is not the same as no filter having been
configured. When a user reports "missing" events for changes that really happened, check the
filter before the watch: the default `confidence >= 90` on job change and promotion eats events
silently. Two layers can each exclude everything — the search and the filter — so read both
before concluding events are missing, and loosen one at a time.

## Updating a classic signal

**Name, schedule, and filter are always editable** with `--name`, `--schedule`, `--filter`, and
`--clear-filter`. Beyond those, what `update` accepts is per type and narrower than what
`create` took, so check `clay signals update --help` rather than assuming a field that was
settable at creation still is.

**`update --input` changes only the keys it names, and replaces each of them whole.** Keys it
leaves out are untouched, so an update changing `segmentIds` does not disturb `filters` and
vice versa. `segmentIds` is the one key that requires an audiences signal — a table-based one
cannot be given audiences to watch.

**In a workspace with the guide, `update --input` may hand the signal over first.** A live
audiences signal of a type the guide builds moves into the guide, and the edit is saved as its
draft, waiting for `publish`. From then on it is a guide signal: `SKILL.md` covers editing it,
and its `--filter` and `--schedule` belong to the guide. Tell the user before editing one this
way. If the hand-over is held for approval, approving it moves the signal but saves no edit: run
the same `update` again once it is approved. A signal that cannot be handed over is updated in place, as described above.

**What a classic signal watches is fixed once created.** No type lets `update` repoint a
watched table, view, or identifier field, or move a table-watching signal onto audiences —
create a new signal and delete the old one.
