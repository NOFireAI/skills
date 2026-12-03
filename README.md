# NOFire AI skills

Agent Skills that teach coding agents to use NOFire AI's MCP server well: investigate production, check deploy risk before merging, work an investigation to a fix, and build Agent Studio agents.

## Why

The [NOFire AI MCP server](https://docs.nofire.ai/mcp/getting-started) gives your agent tools that read production's record. These skills teach the agent to use those tools correctly: what each tool returns, where its limits are, and how to report back to you. Without them, an agent tends to repeat a tool's output as its conclusion.

## Skills

Your agent loads a skill when your request matches the skill's description. You don't need to name it.

| Skill | Use it when | Tools it uses |
|---|---|---|
| [`investigating-production-from-the-ide`](skills/investigating-production-from-the-ide/SKILL.md) | You ask about production from your editor: "was checkout slow last night?", "what changed in payments-api?", "is production OK?" | `nofire_list_applications`, `nofire_search_entities`, `nofire_get_entity_changes`, `nofire_find_related_incidents`, `nofire_get_entity_metrics` |
| [`checking-deploy-risk-before-merge`](skills/checking-deploy-risk-before-merge/SKILL.md) | A change is about to merge, or you ask "is this safe to deploy?" | `nofire_assess_deployment_risk`, `nofire_find_related_incidents`, `nofire_get_entity_dependencies`, `nofire_get_entity_changes` |
| [`working-a-nofire-investigation`](skills/working-a-nofire-investigation/SKILL.md) | You want to pick up, fix or follow up on a NOFire AI investigation | `nofire_find_investigation`, `nofire_get_investigation`, `nofire_report_step_applied`, `nofire_ask_question`, `nofire_retest_hypothesis` |
| [`building-agent-studio-agents`](skills/building-agent-studio-agents/SKILL.md) | You build, test or debug an Agent Studio agent, or its Slack posts look wrong | `nofire_get_build_guide`, `nofire_test_agent`, `nofire_get_agent_tests`, `nofire_list_agent_posts` |
| [`writing-agent-studio-workflows`](skills/writing-agent-studio-workflows/SKILL.md) | You write or test an Agent Studio workflow | `nofire_get_workflow_grammar`, `nofire_check_workflow`, `nofire_run_workflow_test`, `nofire_get_test_coverage` |

## Before and after

You ask your agent to check a pull request that changes `ApplyDiscount` in the `checkout` service.

Without the skill, the agent calls the risk tool and copies its answer:

```
Risk: MEDIUM (54/100). 40 services affected. No past incidents.
```

With `checking-deploy-risk-before-merge`, the agent searches incident history at a lower confidence, finds that the changed function was a root cause before, and reports real callers instead of a dependency count:

```
### Production risk

**High** | checkout on prod-us
- The changed ApplyDiscount was the root cause of INV-123 (confidence 0.7, validated by a person)
- Callers: storefront ingress (user traffic)
- NOFire AI score: Medium 54/100 (change velocity)
Rollout: business hours, watch checkout error rate for 1 hour. Rollback: revert the pull request.
Not checked: discount cache behaviour after a restart.
```

## Install

### Before you start

- You need a NOFire AI account.
- Connect the NOFire AI MCP server to your agent, as `NOFireAI`. The skills refer to the server by that name.

### Connect the MCP server

Sign in with your NOFire AI account. No key is stored on your machine.

1. Add the server without a key:

   ```
   claude mcp add --transport http NOFireAI https://mcp.nofire.ai/mcp
   ```

2. In Claude Code, run `/mcp`, choose `NOFireAI`, then **Authenticate**. Your browser opens. Sign in and approve.

Other MCP clients work the same way: add the URL with no header, then sign in when the client asks.

For CI or a server, use an API key from the NOFire AI dashboard instead. Keep it in an environment variable and send it as a bearer token. Never paste the key into a file you commit. See the [MCP setup guide](https://docs.nofire.ai/mcp/getting-started).

### Install the skills in Claude Code

1. Add the marketplace:

   ```
   /plugin marketplace add NOFireAI/skills
   ```

2. Install the plugin:

   ```
   /plugin install nofire@nofire-skills
   ```

### Other agents that read Agent Skills

Cursor, Codex, Gemini CLI and other agents that support Agent Skills can install the skills with the `skills` CLI:

```
npx skills add NOFireAI/skills
```

To install one skill, add `-s` and the skill name:

```
npx skills add NOFireAI/skills -s checking-deploy-risk-before-merge
```

### Manual copy

1. Clone this repository:

   ```
   git clone https://github.com/NOFireAI/skills.git nofire-skills
   ```

2. Copy the skill folders you want into your agent's skills directory. For example, `.claude/skills/` for Claude Code, or `.agents/skills/` for agents that use the generic location:

   ```
   cp -r nofire-skills/skills/checking-deploy-risk-before-merge your-project/.claude/skills/
   ```

## How the skills were built

Each skill was written test-first, following the [writing-skills method](https://github.com/obra/superpowers/tree/main/skills/writing-skills). We ran each task without the skill and recorded what the agent got wrong, wrote the skill to address those failures, then ran the same task with the skill to confirm the change.

## Contributing

Read [`CONTRIBUTING.md`](CONTRIBUTING.md) before you open a pull request. Open an issue first to propose a new skill.

## Security

To report a vulnerability, email [security@nofire.ai](mailto:security@nofire.ai). Don't open a public issue for it.

## License

Apache License 2.0. See [`LICENSE`](LICENSE).
