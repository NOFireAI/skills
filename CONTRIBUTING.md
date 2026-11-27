# Contributing

Thank you for helping improve these skills. This page explains how to propose a skill and what a pull request needs.

## Propose a skill

1. Open an issue first. Describe the task, the NOFire AI MCP tools it uses, and what an agent gets wrong without guidance.
2. Wait for a maintainer to agree on the scope before you write the skill.

## Skill format

Each skill is a folder under `skills/` that follows the [Agent Skills specification](https://agentskills.io/specification):

- `SKILL.md` with YAML frontmatter: `name`, `description`, `license`, `compatibility` and `metadata`. Copy them from an existing skill.
- Optional `references/` for detailed material the skill links to.

Add the new folder to `skills` in `.claude-plugin/plugin.json` and to the table in `README.md`.

## Write it test-first

1. Run the task without the skill and record what the agent does. This is the baseline.
2. Write the skill to address the failures you saw, and nothing more.
3. Run the same task with the skill and record the result.

Include both runs in the pull request description. A skill without a baseline is not reviewed.

## Rules

- **Name:** a gerund phrase in lowercase letters, digits and hyphens, matching the folder name, for example `checking-deploy-risk-before-merge`.
- **Description:** third person, starting with "Use when...". List the triggers only. Don't summarize the workflow: an agent that reads a summary in the description may follow it instead of reading the skill.
- **Size:** keep `SKILL.md` under 500 lines. Move heavy material, such as long tables and templates, into `references/`.
- **Tool names:** mention each MCP tool fully qualified the first time, for example `NOFireAI:nofire_get_investigation`.
- **Examples:** use generic names (`checkout`, `payments-api`, `prod-us`, `INV-123`, `#ops-alerts`). Never include internal names, customer data, real incident ids, tokens or URLs from a real account.
- **Style:** short sentences, active voice, no em dashes, no emoji.

## License

By contributing, you agree that your contributions are licensed under the [Apache License 2.0](LICENSE).
