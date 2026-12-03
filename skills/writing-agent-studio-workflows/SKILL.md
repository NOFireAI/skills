---
name: writing-agent-studio-workflows
description: Use when writing, changing or testing a NOFire AI Agent Studio workflow (YAML with ${{ }} CEL expressions) over the NOFire AI MCP server, when nofire_check_workflow passes but a run fails with "no such overload", when a workflow test, override or coverage result is confusing, or when deciding what belongs in a workflow versus the agent or a skill.
license: Apache-2.0
compatibility: "Requires the NOFire AI MCP server (https://docs.nofire.ai/mcp/getting-started). Works with Claude Code and other agents that support Agent Skills."
metadata:
  author: NOFire AI
  version: "0.1.0"
---

# Writing Agent Studio workflows

Tools are on the NOFire AI MCP server, configured as `NOFireAI` in the [setup guide](https://docs.nofire.ai/mcp/getting-started): `NOFireAI:nofire_get_investigation` and so on. If you named the server differently, use your name.

## Overview

A workflow is a small deterministic program the agent calls as a tool. Make it do what a model does badly: time arithmetic, verdict tables, string building, and the one approval-gated write. Keep judgment, queries and thresholds in the agent's skill.

Read `NOFireAI:nofire_get_workflow_grammar` before the first workflow of a session. This skill is what the grammar does not warn you about.

## What goes in a workflow

| Put in a workflow | Keep in the agent or a skill |
|---|---|
| Time windows, offsets, "too early, wait N minutes" | Which metrics to read and how to find them |
| A fixed rule: numbers in, verdict out | Thresholds and why (pass them in as inputs) |
| Building and checking a file change before a write | Reading the file (the agent pages through it) |
| The approval-gated write (`approve`, then the write step) | Explaining the result to people |

Prefer **compute-only** workflows: the agent reads, passes numbers in, the workflow decides. A read step on a tool without an `output_schema` (most telemetry tools, GEN-W-001) cannot have its fields checked, so a typo in a field name passes every test.

## CEL rules that bite

1. **Wrap every number in `double()` before arithmetic**, including outputs of earlier steps. A whole number comes back from a step as `int` (4.0 becomes 4), and CEL has no mixed `int`/`double` arithmetic. `NOFireAI:nofire_check_workflow` validates structure, not CEL types, so this fails only at run time with `no such overload`. Comparisons between them work, but wrapping everything is cheaper than remembering which is which.
2. **`switch`:** the step holds `switch: {cel: …}`, and `answers:` and `otherwise:` sit beside `switch:` at step level, not inside it (WF-E-006, WF-E-014, WF-E-017 otherwise). A switch cannot sit inside a `for_each`; use ternaries there and a top-level switch for the overall result, so coverage can count its branches.
3. **Optional inputs:** `has(inputs.x)` / `has(item.field)` before reading. A missing field is an error, not null.
4. **Closing braces:** a map literal ends `} }}` (space before the closing `}}`).
5. **No `slice`, no `lists.range`.** For "the largest/smallest item": `list.filter(a, list.all(b, b.v <= a.v))[0]`.
6. **Times:** `int(timestamp(inputs.t))` for unix seconds; `string(timestamp("1970-01-01T00:00:00Z") + duration(string(secs) + "s"))` back to RFC3339; `now` is the run start. Return RFC3339 or `HH:MM`, never raw unix seconds (agents echo them to people).
7. **`for_each`:** no `output_schema` on the loop step (WF-E-006); give `item_schema` instead. Inside the body, steps read earlier body steps (`steps.x.output`); after the loop, `steps.<loop>.output` is the list of each item's last step output. An empty list is fine; `size()` is 0.
8. **Writes:** every write step needs `approval: ask` to save over MCP. `NOFireAI:nofire_check_workflow` accepts `allow`, but the save is refused (GEN-E-001); a person sets `allow` in the dashboard editor. `vcs_propose_change` file content cannot be built from data (WF-E-032): a workflow can create a new file only from text written in the spec, with patterned slots. An edit of an existing file is proposed by the agent; the workflow can build and check the new text and return it.
9. **Size limits:** one expression is at most 4,096 bytes (WF-E-037): split it into steps. All expressions of a spec together are at most 32 KiB; the save is refused above that.
10. **`item_schema` declares every field the loop body reads** (WF-E-026: `undefined field`).
11. **`max_polls` is a literal integer** (WF-E-020), never an expression.
12. **Step ids are not CEL words:** `loop` and similar are refused (WF-E-028).

## Waiting, and checking a change after it merges

A poll cannot wait for a clock time: `now` is fixed at the run start, and `until` sees only the tool result. To act some time after a merge, let the agent wait: `schedule_check` with `after: "merge"` (at most 1440 minutes). Then the agent reads the signals and calls a compute-only judging workflow. Once, `time()` failed on `grafana_query_metrics` while `vector(1)` worked and its sample carried the time; do not build a wait on that.

A compute-only judge for "did the fix work":
- Inputs: one item per check with `value`, `limit`, `bad_when` (`above` or `below`), an optional `baseline`, and a `ratio` (default 1.5).
- A check is bad only when it is beyond its limit and, when a baseline is given, beyond the baseline by the ratio. Exactly at the limit or the ratio is ok. A check with no value is unknown, never 0.
- Output: keep, propose going back or unknown, the worst check, and one line for the agent to post.

Every number in a workflow is a policy input with the skill's default, and the agent passes the whole policy on every call, so an edited setting takes effect.

## Test loop

| Step | Tool | Notes |
|---|---|---|
| Validate | `nofire_check_workflow` | WF-E blocks a save; passing proves nothing about CEL types. |
| Try before saving | `NOFireAI:nofire_run_workflow_test` with an inline `spec`, `inputs`, `overrides` | Simulated: no data read, no write. Keep one canonical YAML file and paste from it so checked, run and covered specs are identical. |
| Save cases | `NOFireAI:nofire_save_test_cases` | At most 50 per workflow. Names must be unique (`name_taken`). A case is tied to the spec shape; `fits: false` after a change means update it. |
| Run | `nofire_run_workflow_test` with `test_case: <id>` only | At most 5 runs at a time per account. |
| Read | `NOFireAI:nofire_get_test_runs` | Compare each output field with the expected value, not just `succeeded`. |
| Coverage | `NOFireAI:nofire_get_test_coverage` (`workflow` or `spec`, at most 5 run ids per call) | Counts only runs of the latest revision; re-run cases after every save. Sees steps, switches, returns and loop sizes, not the branches inside a CEL ternary: keep your own table of branches and the case that hits each. |

Overrides: `{"steps": {"<step id>": {"output": …}}}`. Every read and poll step needs an output override, even one the case does not reach; every AI switch needs an `answer`; an `approve` step takes `decision`. A step inside a loop is keyed by its bare id, and the override is reused for every item.

Inputs that break the input schema are refused before a run (`WF-T-001`), with no run id. Test validation that way, not as an `expected_outcome: failed` run.

## Designing cases

- One case per path of the rule, plus every boundary (`>` vs `>=`) and an empty list.
- A boundary case must pass every earlier check in the order, or it stops early and never tests the boundary.
- Pick values a plausible wrong implementation would fail (min instead of max, `>=` instead of `>`). Reaching a branch is not proving it.
- Use numbers exact in binary at boundaries (1, 1.5, 1.75, 2, 3), so `==` at a limit means exactly equal.
- Before trusting coverage, check every counted run has the same `spec_hash`.
- Replay real data: when an agent test shows a simulated call to the workflow, save its exact arguments as a case. This is the only way to test the agent and the workflow together.
- Check the rule independently. Cases written by the rule's author share its misreadings. A separate agent works the expected outputs from the skill text and the inputs only, without the workflow; compare field by field.

## Saving and versions

- Save only after the person says yes. Save the workflow before any agent spec that names it (SPEC-E-024 otherwise).
- `NOFireAI:nofire_save_workflow` needs `expected_revision`; on `revision_conflict` read again and merge.
- A published agent pins the workflow revision it was published with. A new revision changes nothing live until the agent is published again. `NOFireAI:nofire_get_workflow` shows `used_by`.

## Common mistakes

| Mistake | Fix |
|---|---|
| Trusting `Valid: true` | Run at least one case per path before saving. |
| `int * double` from a step output | `double(steps.x.output.v)` |
| Coverage "complete" means tested | It ignores ternary branches; keep a branch table. |
| A Grafana read step inside the workflow | Read in the agent; pass numbers to a compute-only workflow. |
| Editing an existing file with `vcs_propose_change` in the workflow | Build and check the text in the workflow; the agent proposes it with `approval: ask`. |
| Returning unix seconds | Return RFC3339 or `HH:MM`. |
| A write step with `approval: allow`, saved over MCP | Refused (GEN-E-001). Use `ask`, or drop the write and let the agent post. |
| A poll that waits 24 hours for a clock time | `schedule_check` with `after: "merge"` in the agent, then a compute-only judge. |
| One long expression for a whole row | Split it into steps under 4,096 bytes each. |
