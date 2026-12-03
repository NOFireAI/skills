---
name: investigating-production-from-the-ide
description: Use when an engineer in the editor asks about production through the NOFire AI MCP server (nofire_get_cluster_summary, nofire_search_entities, nofire_get_entity_changes, nofire_get_entity_metrics), such as "was X slow last night?", "what changed in Y?", "what depends on Z?", or "is production OK?", and no NOFire AI investigation exists for it yet.
license: Apache-2.0
compatibility: "Requires the NOFire AI MCP server (https://docs.nofire.ai/mcp/getting-started). Works with Claude Code and other agents that support Agent Skills."
metadata:
  author: NOFire AI
  version: "0.1.0"
---

# Investigating production from the IDE

Tools are on the NOFire AI MCP server, configured as `NOFireAI` in the [setup guide](https://docs.nofire.ai/mcp/getting-started): `NOFireAI:nofire_get_investigation` and so on. If you named the server differently, use your name.

## Overview

The NOFire AI MCP server lets a coding agent read production's record: services and where they run, what changed, what depends on what, past incidents and the knowledge base. It does **not** run metric or log queries: `NOFireAI:nofire_get_entity_metrics` returns ready-made queries, not values. So from the IDE you establish context and leads, say plainly what you could not measure, and hand over the queries or a full investigation.

If an investigation already exists for the problem, use the working-a-nofire-investigation skill instead.

## Steps

1. **Pin the question.** Service, environment and a time window in UTC. "Last night" becomes a window you write down.
   Then `NOFireAI:nofire_find_investigation` with the symptom. An investigation that covers the window is the best evidence you will get: read it with `NOFireAI:nofire_get_investigation` (and use the working-a-nofire-investigation skill when the engineer wants it fixed). One that covers only part of the window is a lead for the rest.
   When the hand-over lists blind spots or open questions, ask NOFire AI to read them with `NOFireAI:nofire_ask_question` (for example traces it never queried, or where a rule is defined).
2. **Find production.** `NOFireAI:nofire_list_applications` (then `NOFireAI:nofire_get_application`) shows where each service runs in each declared environment. Production is what the account declared. Use those exact cluster names everywhere: a cluster name that does not match returns a quiet "NOMINAL, nothing happened" summary, not an error.
3. **Confirm the entity.** `NOFireAI:nofire_search_entities` with the cluster; use `match_type` exact rows only.
4. **Start wide when unsure:** `NOFireAI:nofire_get_cluster_summary` with `hours` covering the window: hot entities and recent investigations.
5. **What changed.** `NOFireAI:nofire_get_entity_changes` for the service with `hours` reaching back to the window. It returns at most 100 events, newest first: on a busy service it may not reach the window at all (check the oldest event's time). Then narrow: query the specific ReplicaSet or pod name (from a change event) to see when it started and stopped serving. `NOFireAI:nofire_get_recent_deploys` is cluster-wide and fills up the same way.
   When a log stream, metric, job or datasource the alert reads is missing, also read the repository history (gitops, deploy manifests, ingress files): a component removed from the request path explains a missing stream, and its alert is obsolete.
6. **Past incidents.** `NOFireAI:nofire_find_related_incidents` for the service and its dependencies, with `min_confidence` 0 when looking for leads. Read each root cause's confidence; they carry dates, not times.
7. **Dependencies.** `NOFireAI:nofire_get_entity_dependencies`: callers, what it calls, what it uses. An empty list means "none" only when its coverage is `covered`; otherwise "unknown".
8. **Knowledge.** `NOFireAI:nofire_search_knowledge` for the service wiki and runbooks: label conventions, owners, known issues.
9. **Metrics.** `nofire_get_entity_metrics` gives the queries for the service's signals. You cannot run them from here: give the engineer the exact query for the window, or suggest asking NOFire AI in Slack or the dashboard, which runs them.
10. **Answer.**

## Answer shape

```
<Yes / No / Unknown> | <service> <signal> in <window UTC>, <the measured value and its normal, or "not measured">
- What changed: <deploy or change, with time and link, or "nothing in the window">
- Leads: <incident or dependency, with its confidence>
- Not checked: <what the MCP tools could not read>
Next: <the query to run, or "ask NOFire AI to investigate <service> <window>">
```

Certainty words: confirmed (measured, alternatives ruled out), likely (measured), possible (a lead), unknown (not read). A change that lines up in time is a lead, never a cause, until something measured connects them.

## Common mistakes

| Mistake | Fix |
|---|---|
| Saying "it was slow" without a value | The MCP tools read no metric values. Say "not measured" and give the query. |
| Trusting "NOMINAL" for a cluster | Confirm the cluster name first; a typo looks quiet. |
| Reading 100 change events as "nothing older happened" | The cap cut them. Narrow to the pod or ReplicaSet. |
| Treating an incident's root cause as fact | Quote its confidence; below 0.5 is a lead. |
| Blaming the deploy that lined up in time | A lead until a measured signal ties them. |
| Guessing which environment is production | `nofire_list_applications`. |
| Treating a missing log stream as an outage, or re-pointing its alert | Check the repository history for a decommission first. |
