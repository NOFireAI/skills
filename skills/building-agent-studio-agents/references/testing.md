# Testing an agent before hand-over

All of these are simulated: writes never run, nothing is posted, no person is asked to approve. Tests read live data.

## Tools

| Goal | How |
|---|---|
| Replay real traffic | `NOFireAI:nofire_list_agent_posts` (filter by `agent` or `channel`), then `NOFireAI:nofire_test_agent` with `post_id`. Include posts the agent must ignore: they should come back `skipped` with a relevance score below the floor. |
| A scheduled run | `nofire_test_agent` with `text` set to the trigger's prompt and `instructions` "The automation was started by a schedule (<cadence>)." |
| A reply in a thread | `nofire_test_agent` with `text` "details" or "why" and `instructions` describing the thread. |
| A past event | Put the event time and "as of <T>" in the text, then check every read in the result used T. |
| Read a result | `NOFireAI:nofire_get_agent_tests` with **one run id per call**. Answers over 25,000 characters are refused: narrow the question (one service, one workload) and test again. With several ids, each tool result is cut to 500 characters. |
| The workflow the agent calls | Agent tests never run workflows: the call shows as simulated and the model usually answers "unknown". Copy the simulated call's exact arguments into a workflow test case and run it (see writing-agent-studio-workflows). |
| A metric or label name | A test whose text says "run exactly these queries at <T> and report raw results". `NOFireAI:nofire_discover_series` lists names only for Prometheus and Loki, and only after the person says yes. |
| Read an agent spec | `NOFireAI:nofire_get_agent` in markdown; JSON is refused over 25,000 characters. |

`schedule_check`, an Agent Studio tool inside the agent (not an MCP tool), is not offered in tests. A path that waits shows only in the message text; check it in the first live thread.

## What to check in each result

- **The answer text:** is it exactly the template? Would you want it in the channel? Count the lines.
- **Every tool call:** status (ok, failed, refused, simulated), its arguments, and the time it read.
- **Simulated writes:** their full arguments (title, body, the diff).
- **`relevance`:** the verdict and score, for posts the agent should skip.
- **`left_out`:** what the test could not do.
- **Knowledge used:** the skill revisions loaded are the ones you expect.

Run 2 to 3 reps of each wording before deciding it works. One sample lies; different shapes across reps mean the wording is not binding.

## What a draft test cannot show

- Workflow calls are simulated, so the real result and a missing workflow never show. Tell the agent "treat <workflow> as not among your tools" to test the guard's wording only.
- `schedule_check` is not offered, so a wake after a merge never runs.
- A result over 25,000 characters cannot be read. Give the reads in the instructions to keep it small.

## Live runs and regression cases

| Goal | How |
|---|---|
| List live conversations | `NOFireAI:nofire_list_agent_runs`: one row per Slack thread, ask or automation, with `workflow_calls`, failures and approvals. |
| Read one | `NOFireAI:nofire_get_agent_run`: each run's tool calls (workflow calls by name), the relevance gate decision and the knowledge used. |
| Keep a bug as a case | `NOFireAI:nofire_save_agent_case` with the run id. The copy is masked. |
| Replay cases on the draft | `NOFireAI:nofire_list_agent_cases`, then `NOFireAI:nofire_run_agent_cases`, at most 3 at once. There is no automatic grading: compare the answer with the recorded one yourself. |
| Ask the published agent | `NOFireAI:nofire_run_agent`. Read tools only. |

Save every live bug as a case and replay the cases before each publish.

## Check a rule independently

A workflow's cases are written by whoever wrote the rule, so a misreading passes them. Give a separate agent the skill text and the inputs only, have it work the expected outputs by hand, and compare field by field.
