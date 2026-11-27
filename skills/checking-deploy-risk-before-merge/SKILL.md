---
name: checking-deploy-risk-before-merge
description: Use when a code change is about to be merged or a pull request opened in a repository whose services run in production, and the NOFire AI MCP server (nofire_assess_deployment_risk, nofire_analyze_blast_radius, nofire_find_related_incidents) is available, or when asked "is this safe to deploy?" or "what could this break?".
license: Apache-2.0
compatibility: "Requires the NOFire AI MCP server (https://docs.nofire.ai/mcp/getting-started). Works with Claude Code and other agents that support Agent Skills."
metadata:
  author: NOFire AI
  version: "0.1.0"
---

# Checking deploy risk before merge

Tools are on the NOFire AI MCP server, configured as `NOFireAI` in the [setup guide](https://docs.nofire.ai/mcp/getting-started): `NOFireAI:nofire_get_investigation` and so on. If you named the server differently, use your name.

## Overview

Before a change merges, answer three questions from production's own record: which running services does it reach, has this code or service broken production before, and what depends on it. Write the answer into the pull request as one short section a reviewer reads in ten seconds.

The risk score is one input, not the verdict.

## When to skip

Changes that never reach production: documentation, tests only, comments, local development config. Say "Production risk: none (no production code)" and stop.

## Steps

1. **Map changed files to services.** For each changed file, find which deployable reaches it: the entry point (`cmd/<service>`, the service's own package) or a shared package and which services import the changed function. A shared package reaches only the services that call the changed code, not everything that imports the package.
2. **Find production.** `NOFireAI:nofire_list_applications` shows each Application's declared environments and the clusters they run in; production is what the account declared, never a guess from a cluster name. Use those exact cluster names. A wrong cluster name is not an error: the tools answer as if everything were quiet.
3. **Confirm entity names.** `NOFireAI:nofire_search_entities` with the cluster. Use only rows with `match_type` exact; a fuzzy match is a suggestion, not the service.
4. **Read, per affected service in each production cluster:**
   - `NOFireAI:nofire_assess_deployment_risk`: the score and its factors.
   - `NOFireAI:nofire_find_related_incidents`: run it with `min_confidence` 0.5 and `days` 180 as well as the defaults. The risk score's incident factor can read 0 while this search finds incidents, so do not stop at the score. Look for incidents whose root cause names a file or function this change touches: that is the strongest risk signal there is.
   - `NOFireAI:nofire_get_entity_dependencies` (or `NOFireAI:nofire_get_application`): the real callers (`upstream`, `routed_from` ingresses) and what it uses. Judge an empty list only when its coverage is `covered`.
   - `NOFireAI:nofire_get_entity_changes` with `hours` 24: how often this service is deployed, and whether another change is in flight.
5. **Judge.** The verdict is your judgment from the evidence; the score is a floor.
   - **High:** an incident root cause names the changed code; or a real caller path from users; or a migration, auth, config key or removed route in the diff.
   - **Medium:** a shared path several services run, or a critical dependency, with no incident history on it.
   - **Low:** one service, no incident history on the code, no external callers.
6. **Write the section** (template below) and say what you could not determine.

## Reading the tools correctly

| Tool output | What it means |
|---|---|
| Risk score HIGH or MEDIUM | Weighted from blast radius, incident history, dependency depth and change velocity. Frequently deployed services score high by velocity alone. Treat it as a floor. |
| "Affected services" or blast-radius count | Counts dependencies, which can include repositories, config and secrets, not only callers. Use `nofire_get_entity_dependencies` for who actually calls the service. |
| Incidents 0 in the risk factors | Not proof of none. Run `nofire_find_related_incidents` at lower confidence. |
| `nofire_find_related_incidents` results | Root causes with a confidence. Below 0.5 is a lead. "Validated by a person" is strong. They carry dates, not times. The count can differ between calls: cite incidents by id, not by number. |
| An empty result for a cluster | Maybe a wrong cluster name. Check with `nofire_search_entities`. |

## Pull request section

```
### Production risk

**<High | Medium | Low>** | <services> on <production clusters>
- <the strongest evidence, e.g. "the changed ApplyDiscount was the root cause of 3 checkout incidents (INV-123)">
- Callers: <real callers, or "none (worker)">
- NOFire AI score: <level> <n>/100 (<the factor that drives it>)
Rollout: <standard | business hours, watch <signal> for 1 hour | staged>. Rollback: <how>.
Not checked: <what you could not determine>.
```

At most 6 lines. Name the incident or investigation that makes it risky; do not paste the tool output.

## Common mistakes

| Mistake | Fix |
|---|---|
| Copying the score as the verdict | Judge from incidents on the changed code and real callers. |
| Reporting "40 services affected" | Those are dependencies; report real callers. |
| Concluding "no incidents" from the risk factors | Run the incident search at confidence 0.5, 180 days. |
| Guessing the production cluster | `nofire_list_applications`. |
| Using a fuzzy entity match | Exact matches only. |
| Every service that imports a shared package | Only the services that call the changed code. |
