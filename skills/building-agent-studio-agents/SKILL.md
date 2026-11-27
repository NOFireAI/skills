---
name: building-agent-studio-agents
description: Use when building, changing, testing or debugging a NOFire AI Agent Studio agent, skill or trigger over the NOFire AI MCP server, or when an agent's Slack posts are wrong, too long, show emoji codes or asterisks as text, show emoji that do not render, say "The agent did not produce an answer", or post on runs that found nothing.
license: Apache-2.0
compatibility: "Requires the NOFire AI MCP server (https://docs.nofire.ai/mcp/getting-started). Works with Claude Code and other agents that support Agent Skills."
metadata:
  author: NOFire AI
  version: "0.1.0"
---

# Building Agent Studio agents

Tools are on the NOFire AI MCP server, configured as `NOFireAI` in the [setup guide](https://docs.nofire.ai/mcp/getting-started): `NOFireAI:nofire_get_investigation` and so on. If you named the server differently, use your name.

## Overview

`NOFireAI:nofire_get_build_guide` gives the procedure: read the catalogue, write, check, save after a yes, test, hand over. This skill is the platform behaviour around that procedure, observed while building and running agents on the platform. Read the build guide first, then this, before you write a spec, a skill or a message template.

For workflows, use the writing-agent-studio-workflows skill.

## Design rules

1. **Skills hold judgment, workflows hold arithmetic and the write.** Queries, thresholds and "what to check" go in an agent skill (runbook). Time math, verdict tables and the approval-gated write go in a compute-only workflow the agent calls with numbers it read.
2. **Discover, don't list.** Services, metrics and dependencies change. Find them each run (entity tools, the backend's metric catalogue, the new image on pods) and answer "unknown: <what was missing>" when discovery finds nothing. Hard-coded lists go stale silently.
3. **Read production, on purpose.** Find which connection holds production (`NOFireAI:nofire_list_tools` shows each tool's connections) and pass it explicitly when the tool takes a connection name. Production is what the account declared (`NOFireAI:nofire_list_applications`), never guessed from a cluster or connection name.
4. **Judge against normal, with floors.** A signal is bad only when it is worse than before AND worse than the same window 1 and 7 days earlier, above an absolute floor, with enough events. Every threshold you invent is a placeholder: say so, and tune after two weeks of shadow runs.
5. **One anchor time T for every read.** T is now in a live run, or the time a person names. Event times (when the deploy was posted, when the alert fired) are separate inputs. Tools default to the current clock, so an unanchored replay of an old event reads today's data.
6. **Runs are stateless.** "Already reported", "for an hour", "superseded" are computed from history each run (the same test one window earlier), never remembered.
7. **Stay silent through `not_for`.** List every post shape in the channel that is not for the agent: other bots, other agents, alerts it does not own, people talking. The relevance judge reads it.

## Spec settings that matter

- `max_rounds: 16` when the agent reads more than a few things (default 6, maximum 16). `max_tool_iterations` is ignored (SPEC-W-015). Too few rounds ends the run with no text.
- Writes: `approval: ask` (a person approves in Slack) or `deny`. Tools that only read: `allow`.
- Save order: workflows, then skills, then the agent draft (SPEC-E-024 when a named workflow is not saved yet).

## The message is a recipe

Write each message as a template: what the answer IS, part by part. Prohibitions ("never narrate", "no text before the template") do not stop the model from writing its reasoning, and everything in the final text is posted. See [references/slack-messages.md](references/slack-messages.md) for the format Slack actually renders and the template shapes.

## Quiet runs

An empty answer is not silence: it posts "The agent did not produce an answer." So for an agent that should speak only when something is wrong:
1. Prefer an **alert trigger** on the symptom, so the agent runs only when there is something to judge.
2. A **daily or weekly schedule** may post one plain line: "Nothing to report | <what was checked, with numbers>".
3. **Never** a high-frequency schedule (hourly, every 15 minutes) for a "post only when wrong" agent.
Tell the person which of these you chose and why. A scheduled run always posts something, so do not promise silence on a schedule.

## Test before you hand over

All tests are simulated: writes never run and nothing posts. Run 2 to 3 reps before trusting a wording. Read [references/testing.md](references/testing.md) for each test tool, its limits and what to check.

## Hand over

Tell the person:
- nothing over MCP publishes or adds a trigger; they publish in the dashboard, then add the trigger;
- a published agent pins the skill and workflow revisions it had at publish, so a later skill save reaches it only after another publish;
- which names (metrics, labels, file paths) nothing checked;
- after publishing: check the version diff (Versions tab) and the triggers (Configure tab), then read the first live run in Slack.

Platform behaviour that may change is in [references/known-limits.md](references/known-limits.md). Verify a limit with a test when it decides a design.

## Common mistakes

| Mistake | Fix |
|---|---|
| "On a quiet run, answer nothing" | Posts "did not produce an answer" every run. Use the quiet-run choices. |
| A rule "work silently, write only the message" | Write the message as a template; keep reasoning short; it still leaks. |
| `*bold*`, emoji or `:emoji:` in templates | `**bold**` status word, no emoji (references/slack-messages.md). |
| Trusting a green agent test that called a workflow | Agent tests never run workflows. Replay the simulated call's arguments as a workflow test. |
| Replaying a past event and reading today's data | Anchor every read at T. |
| A static list of services or metrics in the skill | Discover each run; fall back to "unknown". |
| Expecting a skill edit to change the live agent | Publish the agent again. |
| Promising thread replies ("details", "why") reach the agent | Depends on the trigger that made the first post; check with one real reply after publish. |
