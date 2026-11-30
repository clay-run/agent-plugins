---
name: workflows-add-person-to-sequence
description: Add people from a workflow to a Clay sequence's lead list with the "Add person to sequence" action (`add-person-to-sequence`). Use when a workflow should put the people it finds or enriches into a sequence, or when the user asks to add, send, or enroll workflow leads into a sequence, or remove a person from this node’s lead list. Also use when the user asks to delete an existing Add person to sequence node.
---

# Adding people to a sequence from a workflow

Before using this skill, read the `clay` entry skill if you haven’t already this session, and follow its access guidance.

Check `clay workflows actions list` before adding a sequence step. If it lists
`add-person-to-sequence`, follow this skill. If it lists only the legacy sequence action
`enroll-lead-in-sequence`, follow `/workflows-sequence-enrollment`. If neither action is listed,
tell the user that this workspace cannot add a sequence step.

**Add person to sequence** saves one person to Audiences and adds them to one sequence's lead list.
It does not send anything itself: the sequence enrolls people from its lead list on its own schedule
once it is live. Use it for every new sequence step rather than **Enroll in sequence**
(`enroll-lead-in-sequence`), which is being retired.

For the workflow mechanics this builds on (node creation, triggers, input mapping, `$.result.*`
output paths), use the `/workflows` skill and its `data-passing.md`. For writing the sequence
itself, use `/sequences`.

**Every run is a real write, test runs included.** The person is saved to Audiences and becomes a
lead of the sequence. Valid leads will get emailed by a live sequence. For draft or paused sequences,
valid leads will get emailed when the sequence launches or resumes. Get the user's confirmation before test-running, and use addresses they choose.

Before deleting an Add person to sequence node, tell the user that its active sequence pauses
immediately, even before they publish the workflow change. If another node in the same workflow
still uses that sequence, it keeps running. The user can resume a paused sequence in Sequencer.

Deleting the workflow pauses active sequences referenced by its draft or live version.
The sequences remain available in Clay. Restoring the workflow leaves them paused.

To exclude a lead from future selection, use the node’s configured `sequenceId` and follow **Remove a lead added by a workflow** in `/sequences`.

## Attaching the action

- `actionKey: "add-person-to-sequence"`
- `actionPackageId: "b1ab3d5d-b0db-4b30-9251-3f32d8b103c1"`

It runs only as a workflow step. `clay workflows actions test` rejects it with "Add person to
sequence can only be run from a workflow node"; test it with a workflow test run instead.

| Parameter     | Required | Mapping             | Where the value comes from                            |
| ------------- | -------- | ------------------- | ----------------------------------------------------- |
| `sequenceId`  | yes      | `static` only       | `clay workflows actions dynamic-fields` (below)       |
| `email`       | yes      | usually `reference` | the person's email from the trigger or a node         |
| `linkedinUrl` | no       | usually `reference` | the person's professional profile URL, if you have it |
| `phone`       | no       | usually `reference` | the person's phone number, if you have it             |

`email` finds the person in Audiences, or creates them if they are new. `linkedinUrl` and `phone`
help the match; map them when the workflow has them.

Read `$.result.result` before mapping fields into another step.

- `added_to_lead_list` includes `entityId` (the saved Audiences person), `isNewPerson`, `sequenceId`, `sequenceName`, `segmentId`, `email`, `personName` (when available), and `missingFields` (missing recipient email or required template fields).
- `not_added` includes only `result`, `sequenceId`, and `errorMessage`. A missing or malformed email takes this branch.

## `sequenceId` must be a static value from the options

The sequence is a fixed choice, not per-run data. A `reference`, `item`, `llm`, or `map` mapping is
rejected with `inputMappingConfig key "sequenceId" must be a static value`. Resolve the id first:

```bash
clay workflows actions dynamic-fields b1ab3d5d-b0db-4b30-9251-3f32d8b103c1 \
  add-person-to-sequence sequenceId --type select
```

Use only ids from that output. It lists only draft sequences that have no lead list yet.

A sequence that already has a lead list is left out on purpose and cannot be used. That includes a
sequence another Add person to sequence step already uses: the step's segment becomes the
sequence's lead list when the step is saved in the app or adds its first person. Do **not** pick an
id out of `clay sequences list`. Saving a step with a sequence that has a lead list, or is no longer
a draft, fails with "Add person to sequence can only use a draft sequence with no lead list". A
step that keeps its current sequence can still be edited.

When the user names a sequence that is not in the options, tell them why rather than substituting
another. When no sequence fits, or the user wants a new one, create a draft with
`clay sequences create --name "<name>"` and run `dynamic-fields` again: a new sequence takes its
leads from a segment and has no lead list yet, so it appears in the options.

## Building the step

Insert the step after the node that has the person's email, then set its mappings:

```bash
clay workflows nodes insert <workflowId> --input '{
  "target": { "type": "after-node", "nodeId": "<node with the email>" },
  "step": {
    "kind": "action",
    "actionPackageId": "b1ab3d5d-b0db-4b30-9251-3f32d8b103c1",
    "actionKey": "add-person-to-sequence",
    "name": "Add person to sequence"
  }
}'
```

```bash
clay workflows nodes update <workflowId> <nodeId> --input '{
  "inputSchema": {
    "type": "object",
    "properties": {
      "email": { "type": "string", "sourceNodeId": "<node with the email>", "sourcePath": "$.email" }
    }
  },
  "tools": [
    {
      "toolType": "clay_action",
      "actionKey": "add-person-to-sequence",
      "actionPackageId": "b1ab3d5d-b0db-4b30-9251-3f32d8b103c1",
      "inputMappingConfig": {
        "sequenceId": { "type": "static", "value": "<id from dynamic-fields>" },
        "email": { "type": "reference", "expression": "{{email}}" }
      }
    }
  ]
}'
```

`sourcePath` is `$.email` when the email comes from a trigger input. From an enrich node it sits
under `$.result`, for example `$.result.email`, per `data-passing.md`. Read the node back with
`clay workflows nodes get` before testing.

## Testing and results

Start a test run with `clay workflows runs test`, then read the step with
`clay workflows runs steps`. A person who is added shows `result: "added_to_lead_list"`. Running
the same email again succeeds with `isNewPerson: false` and the same `segmentId`.

The first person added sets the sequence's lead list to this step's segment. Until then, a new
sequence has no leads to preview and cannot launch, so suggest one test run before the user
writes or launches the sequence.

Publishing the workflow launches the draft sequences its draft adds people to, unless you pass
`--no-launch-sequences` (see `publishing.md` in `/workflows`). Make sure the user's sequence is
written and ready to send before you publish.

Configuration and access errors fail the step with one of these messages. None of them succeed on retry;
report them to the user:

- "The sequence was not found." The id is not a sequence in this workspace that takes its leads
  from a segment. Resolve it again with `dynamic-fields`.
- "This sequence takes its leads from another lead list." Someone chose a lead list for the
  sequence; this step cannot use it.
- "The sequence's lead list changed while the person was being added." Someone chose another lead
  list for the sequence during the run; as above, this step cannot use it.
- "This sequence has no lead list, and its lead list can only be set while it's a draft." The
  sequence went live before this step added anyone.
- "This sequence has finished."
- "Add person to sequence is not enabled for this workspace." or "This workspace's plan doesn't
  include Sequencer." The workspace cannot use the action.
