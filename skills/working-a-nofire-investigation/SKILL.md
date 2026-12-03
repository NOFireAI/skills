---
name: working-a-nofire-investigation
description: Use when an engineer asks the coding agent to pick up, explain, fix, follow up or close the loop on a NOFire AI investigation (an INV code, an alert or incident link, a dashboard link, or a symptom NOFire AI already investigated), or pastes NOFire AI's "Copy instructions" brief, and the NOFire AI MCP investigation tools (nofire_find_investigation, nofire_get_investigation) are available.
license: Apache-2.0
compatibility: "Requires the NOFire AI MCP server (https://docs.nofire.ai/mcp/getting-started). Works with Claude Code and other agents that support Agent Skills."
metadata:
  author: NOFire AI
  version: "0.1.0"
---

# Working a NOFire AI investigation

Tools are on the NOFire AI MCP server, configured as `NOFireAI` in the [setup guide](https://docs.nofire.ai/mcp/getting-started): `NOFireAI:nofire_get_investigation` and so on. If you named the server differently, use your name.

## Overview

NOFire AI investigates in the background; the coding agent picks up its hand-over, checks it against the code, fixes, and keeps the investigation in the loop so the team sees what was done. The loop: **find, read, check, fix, report, follow up**.

The investigation is a strong lead, not a verdict. Read its confidence, and treat it as a lead until the code check agrees: check its claims against the code that is actually deployed before you change anything.

## The loop

1. **Find.** `NOFireAI:nofire_find_investigation` with what the engineer gave: an INV code, a link or a few words of the symptom.
   - One match: use it.
   - Several (a re-firing alert opens one per firing): show them with time and confidence and ask which; offer the latest as the default.
   - None: it returns the open investigations; show them and ask.
2. **Read the hand-over.** `NOFireAI:nofire_get_investigation`: triage (root cause, confidence, evidence e1…), hypotheses (H1… with verdicts), step reports, saved notes, re-tests and your own threads. When several investigations cover the same alert, read the latest two and compare: verdicts and confidence can differ.
3. **Check against the code.**
   - Work at the commit that was running (the image tag in the hand-over), not a stale local checkout: `git fetch` and read at that sha.
   - Verify each claim the fix depends on: the file and line named, who calls it, how often it runs. Compare the code's behaviour with the evidence's numbers and timing (steady hourly, at each deploy, after a given time).
   - Look for a second cause the investigation did not name, and for commits after the running image that already changed it.
   - Check that what the alert or fix points at still exists. When the log stream, metric, job or datasource it reads is missing, read the repository history (gitops, deploy manifests, ingress files) for a decommission or migration first. An alert that watches a component removed from the request path is obsolete: the fix is to delete it, not to point it at another stream.
4. **Tell the engineer** (template below) before changing code: what NOFire AI concluded, how sure it is, what the code check showed, and the change you propose.
5. **Fix.** The smallest change that addresses the verified cause, with tests, on a branch, as a pull request. Name the investigation in the pull request.
6. **Report and follow up** (next section), at the right moment.

## Reporting back

| Tool | When | Rules |
|---|---|---|
| `NOFireAI:nofire_report_step_applied` | After you ran one of the investigation's **recommended steps** (or tried to). | The step id and title come from the dashboard's "Copy instructions" brief; the hand-over does not list steps. Without a brief, ask the engineer to paste it. `applied` when the step took effect as intended (verified, not just merged); `partial` when part was done; `failed` when it did not take. Summary: what you ran, where (PR, commit, image), and what you saw. A repeat with the same step and outcome records nothing new; a different outcome adds an entry. It refuses while NOFire AI is still answering on the investigation: wait and call again. After a report, NOFire AI offers to re-check the symptoms. |
| `NOFireAI:nofire_ask_question` | When you need NOFire AI to read evidence you cannot (metrics, logs, timing), or to check your code finding. | Ask one concrete, checkable question with your evidence in it, for example where a rule or resource is defined, or to query a blind spot the hand-over lists (such as traces it never read). It opens a thread NOFire AI answers in; read it later with `nofire_get_investigation`. Teammates see only the thread's label until a person saves the answer as a note: tell the engineer to save it when it matters. |
| `NOFireAI:nofire_retest_hypothesis` | When your code check contradicts a hypothesis verdict (H1…). | The reason is the engineer's words: draft it, have the engineer confirm or rewrite it. NOFire AI retests against the incident window; a person accepts or keeps the verdict in the dashboard. You cannot accept it. |

A recommended step from a low-confidence root cause is a lead, not an order. When your check shows it is wrong, do not apply it: call `NOFireAI:nofire_retest_hypothesis` with the evidence (commit, file and line), and tell the engineer why. A person accepts the new verdict in the dashboard.

Never report a step you did not attempt, and never report `failed` because a lookup failed. When no recommended step exists, follow up with `nofire_ask_question` instead.

## Verifying the fix

The MCP tools do not read metric values. After the fix deploys, either report the step (NOFire AI offers a re-check), or ask in the thread: "Do you see any <symptom> on <service> since <deploy time UTC>?" Say in the pull request what will show it worked, and that budget-based alerts trail the fix.

## Message to the engineer

```
**<INV-n>** | <service>: <the root cause in one line> | confidence <c> (<verdict>), <validated by a person | not validated>
- Code check: <agrees | disagrees | partly>: <the one fact that decides it, with file:line>
- Proposed change: <files and what changes>
- Then: <report step <id> | ask NOFire AI "<question>" | retest H<n> with your reason>
```

## Common mistakes

| Mistake | Fix |
|---|---|
| Fixing what the root cause names without reading the code | Check the claim at the running commit first. |
| Reading a stale local checkout | Fetch and read at the image's sha. |
| Picking one of several matching investigations silently | Show them and ask. |
| Reporting a step with an invented title | Steps come from the "Copy instructions" brief. |
| `applied` right after merge | `applied` after it took effect; otherwise `partial`. |
| Retesting with your own reason | The reason is the engineer's words. |
| Assuming teammates see your thread's answer | Only after a person saves it as a note. |
| Re-pointing an alert whose source is missing | Check the repository history for a decommission; an obsolete alert is deleted. |
| Applying a step you have evidence against | Retest the hypothesis with that evidence instead. |
