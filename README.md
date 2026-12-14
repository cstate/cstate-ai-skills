# cState AI skills

Agent skills for [cState](https://cstate.app): the status page generator, the `cstate` CLI, cState Monitor, widgets, the Mac, iPhone and iPad apps and hosted plans. They work with Claude Code, Codex, Cursor and every other agent that reads `SKILL.md`.

## Install

```bash
npx skills add cstate/cstate-ai-skills
```

The command asks which skills and which agents. Other forms:

```bash
npx skills add cstate/cstate-ai-skills --list
```

```bash
npx skills add cstate/cstate-ai-skills --skill cstate-cli
```

```bash
npx skills add cstate/cstate-ai-skills --all
```

Add `-g` to install for all projects and `-a claude-code` (or `codex`, `cursor`) for one agent. Update later with `npx skills update`.

## Skills

Knowledge of the product:

| Skill | Covers |
| --- | --- |
| [`cstate`](skills/cstate/SKILL.md) | Overview: the parts, what is released, where to go |
| [`cstate-cli`](skills/cstate-cli/SKILL.md) | Every `cstate` command, the MCP server and the Claude Code hook |
| [`cstate-status-page`](skills/cstate-status-page/SKILL.md) | Hugo theme: setup, config, content, API, deploy |
| [`cstate-monitorbot`](skills/cstate-monitorbot/SKILL.md) | cState Monitor: checks, incidents, on-call, API |
| [`cstate-embeds`](skills/cstate-embeds/SKILL.md) | Widgets, badges, status in your app and support tools |
| [`cstate-apps`](skills/cstate-apps/SKILL.md) | Mac, iPhone and iPad apps |
| [`cstate-cloud`](skills/cstate-cloud/SKILL.md) | Hosted plans and accounts |

How an agent behaves in a project that uses cState:

| Skill | Use |
| --- | --- |
| [`cstate-ask-approval`](skills/cstate-ask-approval/SKILL.md) | Ask a human before a risky action |
| [`cstate-page-oncall`](skills/cstate-page-oncall/SKILL.md) | Page the person on call |
| [`cstate-status`](skills/cstate-status/SKILL.md) | Read service health |
| [`cstate-post-update`](skills/cstate-post-update/SKILL.md) | Publish a status update after approval |
| [`cstate-skills`](skills/cstate-skills/SKILL.md) | Load runbooks from the team's server |
| [`cstate-incident-first-response`](skills/cstate-incident-first-response/SKILL.md) | First 15 minutes of an incident |
| [`cstate-postmortem-draft`](skills/cstate-postmortem-draft/SKILL.md) | Blameless postmortem |
| [`cstate-safe-deploy`](skills/cstate-safe-deploy/SKILL.md) | Deploy with checks and rollback |
| [`cstate-secret-leak-response`](skills/cstate-secret-leak-response/SKILL.md) | Leaked secret |

## The CLI

Most behaviour skills use the v7 `cstate` CLI (Node.js 20 or later):

```bash
npm install -g github:cstate/cstate-cli#v7
```

The npm release `cstate-cli` 1.0.0 is older and has only the site authoring commands.

## Versions

These skills describe cState v7, which is in preview. The stable status page release is 6.0.2. Where a feature is planned or not public, the skill says so.

## Contributing

Each skill is a folder in `skills/` with a `SKILL.md` and, when needed, `references/`. State only what the code does. Open an issue or a pull request.

MIT licence.
