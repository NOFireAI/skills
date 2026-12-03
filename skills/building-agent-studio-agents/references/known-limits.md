# Known platform limits

These are platform behaviours observed while building agents. They may change: when one decides a design, verify it with a test first.

Tools whose names do not start with `nofire_` (`schedule_check`, `vcs_propose_change`, `grafana_query_metrics`, `log_message_counts`, `vcs_get_file`) are Agent Studio tools that run inside an agent. They are not MCP tools: write them without a server prefix.

## Runs and posting

- `max_tool_iterations` is ignored; `max_rounds` counts (default 6, maximum 16).
- A run whose last turn has no text posts "The agent did not produce an answer."
- Everything in the final text is posted, including reasoning written before the message.
- `schedule_check` ends the run. Write the message first; its reason is shown in the thread. When a run calls it with no text, the platform asks the model once more for a message.
- An @mention of NOFire AI in Slack goes to the general NOFire AI chat, not to a named agent.
- A spec's `automations` and `watch` keys do nothing. Triggers are added in the dashboard after publish.

- Schedule-triggered runs have run without the agent's workflows: no workflow call, and the agent said the workflow was missing. A Slack-triggered run of another agent called its workflow. Guard for it, report it to NOFire AI, and trigger from a Slack post (for example a scheduled Slack message) when the agent cannot work without its workflow.
- The agent has no link to the post that triggered it.
- `schedule_check` takes `after: "merge"`: the minutes (at most 1440) count from the merge of the pull request the agent opened.

## Slack rendering

- Most posts render only `**bold**`, `` `code` `` and `[label](url)`. Single asterisks and `:emoji_codes:` show as text. Use a bold status word, not emoji: emoji may not render reliably.

- `slack_post_message` with `approval: allow` is read as `ask` (SPEC-W-002).

## Versions

- A published agent pins the revisions of its skills and workflows. A later save reaches it only after the agent is published again (SKILL-W-003 says so).

## Writes

- Inside a workflow, `vcs_propose_change` content is restricted to templated, pattern-safe values (WF-E-032); the agent proposes edits of existing files itself with `approval: ask`.
- `vcs_propose_change` writes each file's complete content. Read the file whole first, or the proposal replaces it.

## Names

- In agent specs, `nofire_get_investigation` is listed as `get_past_investigation` (SPEC-W-019).

## Tools

- When a tool takes a connection name, pass the production connection explicitly; the default may not be production.
- Most telemetry tools have no `output_schema`, so no test checks the field names read from their results.
- `grafana_query_metrics` takes no step: read history as instant queries with `offset`.
- `log_message_counts` reads at most 48 hours and can fail on long cluster-wide ranges: read 1-hour samples.
- `vcs_get_file` returns about 200 lines or 6,000 bytes per read: page through large files to the end.
- `NOFireAI:nofire_discover_series` covers Prometheus and Loki only.

## Skills

- An agent skill must be under 12,000 characters and contain no fenced code blocks (the save is refused).
