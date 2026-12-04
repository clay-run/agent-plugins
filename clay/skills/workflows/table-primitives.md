# Preserve table configuration in a workflow

Read the full column settings before building. List the workflow's required
outputs, actions (including writes), and branches, then map the columns they
depend on. Keep fields people need to review or edit visible. Preserve formula
behavior and dependencies. Source rows are optional test inputs.

Before generating node payloads, group the columns by workflow stage and choose
which ones need a node:

- Map field copies, renames, and fixed values directly in the consuming step
  wherever the input mapping supports them. Map structured Claygent outputs
  directly from the Claygent. Keep the research instructions in its prompt.
- Combine pure formulas into one code node when they run at the same point
  on the same record or list item. Calculate intermediate values locally and
  declare outputs for values that people or later steps actually use. For
  example, if four formulas normalize a company domain for a lookup, compute
  them in one step and expose the final domain.
- Keep checks that gate an action before that action. Keep separate steps when
  combining them would change branch reachability, failure handling, list
  cardinality, or write order. If a check only shapes the final result and all
  its inputs are available there, it can run in the final result step.

### Map action inputs and outputs before adding code

For each table action, start with the native workflow action. Check the
action's inputs. Map constants as static values, and map existing values and
response fields directly from upstream nodes. For example, the HTTP method
and a fixed URL belong in the HTTP action's inputs. An action that only uses
these mappings needs no preparation code.

When a group of actions is ready at the same stage and needs computed values,
calculate those values together in one existing or shared code node. For
example, if several independent lookups use the same normalized domain,
normalize and encode it once and compute any remaining lookup URLs together.
Keep the action calls separate. Share code only for the same record or list
item and when the same inputs and execution conditions apply. If one action's
formula can fail, preserve its individual review outcome and keep unrelated
actions eligible. Leave calculations behind their own gate whenever moving
them earlier would change when they run or can fail.

Consume an action's existing outputs directly where possible. Keep any
required result mapping, failure or review behavior. When they share a stage,
produce those values together instead of wrapping each action just to copy
its response. Do not embed a separate general formula interpreter in each
action's preparation or result node. Before saving, inspect each action
preparation and result step to check which calculations or behaviors require
it.

Preserve the column dependency graph, not the table's visual column order. Columns
that depend only on trigger inputs or a shared formula belong on independent
branches. Do not chain an unrelated classifier, saved Claygent, or function behind
an enrichment action: that adds a new dependency and can suppress those columns
when the enrichment fails. Apply each column's original run condition to its own
branch and join only where downstream logic actually consumes multiple results.

For a saved Claygent, reuse its actual ID and bind every referenced variable. For a
table function, resolve the referenced table with `clay functions get <functionId>`
and attach that exact ID as `tableId` for a `clay_function` tool. A node named after
the function does not preserve the reference. Read back the node after creation to
confirm the function ID and input mappings were persisted. Function nodes expose
their referenced table IDs in `subroutineIds`.

Bring a Send table data (`route-row`) column's destination table into the workflow
instead of writing to it, so each result that would have been a destination row stays in
the workflow. Use the same stage planning to rebuild the destination table's
behavior. A list column (`type: "list"`) sends one row per item, so use list mode
(in `SKILL.md`); a row column (`type: "row"`, the default) needs none. Each row
from a list column also gets the column's shared `rowData` and `nestedData` under
`parent`, so give the per-item nodes those values too. Workflows can't add rows to a Clay table, so don't use `route-row`,
and say so when you report the conversion. If something relies on the destination table
receiving new rows, tell the user.

For a conditional Send table data column, when a nonmatching row has no work or
required output on that branch, use a Rules Conditional with
`rulesConditionalConfig.endRunOnNoMatch: true` and leave the default output
unconnected. The matching route continues to the destination steps. Keep an
explicit fallback only if it returns a required value or performs an action.
Omit code nodes whose sole output is a constant skip message that nothing uses.

Translate legacy Use AI columns into native agent nodes using the original prompt,
model, input bindings, and structured output schema. Inspect supported settings;
disclose any table-only setting that cannot be represented instead of claiming all
settings were copied.

Decide how empty optional table cells map to workflow inputs and outputs before
testing. A string-only output cannot contain null. Normalize empty text values when
that preserves the source formula's behavior, or use a supported nullable schema.
Keep boolean and numeric values typed, and preserve the difference between an
empty value and a meaningful false or zero.

Validate the persisted graph and test the final configuration. In the handoff,
distinguish preserved configuration from paths that actually executed, and identify
any untested changes.

## Search-backed tables

For a DSL search source, read `sources[].search` in `clay tables columns get`.
Use the saved `dslQuery` and `entityType` to create the equivalent Find leads
trigger; do not reconstruct filters from the table name or replace the search
with a manual trigger. If `/workflows-find-leads` is in your catalog, follow it
for the trigger schema.
Preserve the source result limit in the query when the workflow source uses a
query limit. A smaller test limit is temporary: restore the intended limit after
testing and read back the saved source.

The table projection and workflow projection can expose different field paths.
Inspect the actual trigger outputs before mapping derived fields. Preserve
fallback expressions such as LinkedIn URL or profile URL; do not guess structured
location fields by splitting a display string. Disclose any source field or
setting the workflow surface cannot represent.
