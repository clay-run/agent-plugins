---
name: workflows-claygent
description: Build and run Claygent agent nodes in Clay workflows. Use when the user asks for custom LLM research, reasoning, open-ended classification that needs research, drafting, or summarization over records; when no existing routine fits a Claygent task; or when creating or editing a workflow `agent` node.
---

# Claygents in workflows

Before using this skill, read the `clay` entry skill if you haven’t already this session, and follow its access guidance.

A Claygent in a workflow is a dedicated `nodeType: "agent"` node. It is not a Clay action
or function, so its absence from `clay workflows actions list` does not make Claygent
unavailable. Use `/workflows-discover-actions` only for tool nodes.

To sort each record into one of a fixed set of categories from data the workflow already has, or
when the user asks for Jev or a decisions API, use a Classify step instead: a Use AI tool node whose
inputs are listed in `clay workflows nodes insert --help`. Classify does the same job; Clay picks its
model, so don’t set one or say which model or provider it uses. Never set Jev as a Claygent’s model.
For downstream category-based actions, follow “Route Classify results” in `/workflows`: add
a rules Conditional child when the requested paths are clear, or ask about unclear next actions.

If an existing routine already performs the requested task, use the `/routines` skill.
Otherwise build the Claygent workflow here. Read the main `/workflows` skill for graph,
publishing, testing, and presentation rules.

## Create, attach, or edit the Claygent

- To create a Claygent, send a unique `agentName` and its `agentPrompt` together in the
  `clay workflows nodes create` call. An exact name already used in the workspace is rejected.
  Omit `agentModel` to use the workspace default (Auto where enabled). Set it only when the
  user requests a specific model.
- To attach or switch to a saved Claygent, find its ID with `clay claygents list --search <text>`.
  For a regular Claygent, use `clay claygents get <id>` to check its inputs, outputs, and tools.
  Send `agentClaygentId` as the only Claygent field. This attaches the saved Claygent without saving a version.
- To edit the attached Claygent, use `clay workflows nodes update <workflowId> <nodeId>`
  and send only the changed prompt or settings. Omit `agentName` and `agentClaygentId`.
  Saving an edit to a regular Claygent can make a new version Current immediately, even from
  an unpublished draft. Other consumers following Current pick it up on subsequent runs.
- Put every prompt variable in top-level `inputSchema.properties`. Wire upstream values with
  `sourceNodeId` and `sourcePath`, then use the property name as `{{variable}}` in the prompt.
- Set `outputSchema` to a flat field map with a useful description on every field. A
  `select` field's `options` value is a JSON-encoded string containing a non-empty array of
  objects with non-empty `text`, for example:

```json
{
  "signal": {
    "type": "select",
    "description": "Strength of the evidence",
    "options": "[{\"text\":\"Strong\"},{\"text\":\"Weak\"},{\"text\":\"None\"}]"
  }
}
```

If a write rejects an output field or schema, use the validation message to correct it
before testing. Do not retry the same shape.

If the user asks for a numeric score within a bounded set of ranges (for example "80–100
strong, 35–65 mixed, 0–25 weak"), the Claygent prompt must say that the score has to fall
inside one of those ranges.

## Connected tools

A Claygent's tools — MCP servers such as Linear or Notion, routines, document sources, and
web search — are configured on the Claygent, not on the workflow node. An agent node's
`tools` field is always empty, so it says nothing about what the Claygent can use. Read
`clay claygents get <id>` and check `tools`, `internetSearchEnabled`, and
`peopleAndCompaniesSearchEnabled`.

An agent node's `agentInternetSearchEnabled` shows whether its Claygent can search the web.
Set it with `clay workflows nodes update` to turn web search on or off for a regular
Claygent; the change applies everywhere that Claygent runs. Clay models always search the
web, so web search cannot be turned off for them.

When the agent needs a resource behind authentication, such as a private Linear attachment,
first look for a connected tool that already holds that account's credentials, and tell the
Claygent in its prompt to use it. Do not build a separate fetch-and-rehost chain of workflow
nodes for something a connected tool can reach. Connecting a new tool is done in the
Claygent's settings in Clay.

## Choose the source

- For a bounded Clay Search population, use a Find leads trigger and follow the trigger
  guidance in the main `/workflows` skill. Preserve the latest search query and its explicit
  overall limit; never use an estimated result count as the run limit or turn search results
  into workflow inputs by hand.
- For Audiences records, use the trigger/backfill guidance in the main `/workflows` skill.
- For explicit inputs supplied by the caller, use a manual trigger and wire its input schema.

Each Find Leads or Audiences source record starts one workflow run, so the downstream
Claygent reads one person's or company's fields directly from the trigger node.

## Research responsibility

When the task requires public evidence, put the research criteria and source expectations in
the Claygent prompt. The Claygent performs the per-record web research during its run; the
host agent should not manually research every record before launching it.

When the user needs an exact criterion checked by the research — a funding event's date, a
launch in the last 12 months — have the Claygent return it as an output field, left empty when
the evidence does not establish it rather than guessed. Add a conditional that stops
non-matching records only when the user asked to keep just the matches ("only companies
that…", "skip anyone without…"); otherwise every record continues with the field as returned.
Do not claim the Claygent's future research has already verified it.

## Test, run, and deliver

1. Validate the graph.
2. Test the Claygent on one representative record before launching the batch. Inspect the
   actual node output and correct schema, model, prompt, or tool failures first.
3. Bound and preflight the full run using the source query limit and the cost policy from
   `workflows-discover-actions/cost-and-budget.md`.
4. Publish when the source trigger requires the live graph, start the source, and record the
   launch time.
5. List the runs created by that trigger, follow pagination, and wait for terminal states.
   Read actual Claygent outputs with `clay workflows runs get`; use `--node-id` or
   `--verbose` when needed.
6. Build requested CSVs or reports from completed run outputs, not Search preview rows.
   Include completed/failed counts and identify failed records in partial deliveries.
