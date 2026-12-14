---
name: cstate-cli
description: Use the cState command line tool (`cstate`, npm package cstate-cli). Covers writing status page posts (create, draft, validate, audiences), running Hugo (dev, serve, build) and talking to a cState Monitor server (ask, asks, answer, page, status, skills, mcp, hook). Use whenever the user mentions the cstate command, cstate-cli, posting an incident or maintenance from a terminal or CI, asking for approval on their phone, paging on-call, the cState MCP server or the Claude Code hook, even if they do not say "CLI".
---

# cState CLI

One binary, `cstate`, with two halves that share nothing but the name:

| Half | Commands | Needs |
| --- | --- | --- |
| Site authoring (local files) | `create`, `draft`, `validate`, `audiences`, `dev`, `serve`, `build` | A cState site folder. Hugo for `audiences`, `dev`, `serve`, `build`. |
| Server (cState Monitor) | `ask`, `asks`, `answer`, `page`, `status`, `skills`, `mcp`, `hook` | `CSTATE_URL` and `CSTATE_TOKEN` of a cState Monitor v7 server |

## Check the installed version first

The version number does not help: old and new builds both print `1.0.0`. Run `cstate --help` and look for `ask`.

| Build | Install | Commands |
| --- | --- | --- |
| v7 (this skill) | `npm install -g github:cstate/cstate-cli#v7` | All commands below. Node.js 20 or later. |
| npm release 1.0.0 | `npm install -g cstate-cli` | `create`, `draft`, `dev`, `serve`, `build` only. For cState 6 sites. |

If a command below answers `unknown command`, the old npm release is installed. Install the v7 build. Without a global install, use `npx -y github:cstate/cstate-cli#v7 <command>`.

The CLI does not install Hugo. The v7 theme needs Hugo 0.158.0 or later.

## Commands

```text
cstate create [--input <file|->] [--site <dir>] [--json]
cstate validate --input <file|-> [--site <dir>]
cstate draft
cstate audiences --config <file> --output <empty dir> [--site <dir>] [--theme-root <dir>]
cstate dev   [hugo args...]
cstate serve [hugo args...]
cstate build [hugo args...]

cstate ask <title> [--detail <text>] [--agent <name>] [--kind approval|question] [--wait [seconds]] [--expires <seconds>] [--json]
cstate asks [--all] [--json]
cstate answer <id> approve|deny [--note <text>] [--json]
cstate page <title> [--detail <text>] [--agent <name>] [--json]
cstate status [--json]
cstate skills [list] | show <slug> | pull <slug>|--all | push <folder> | rm <slug>
cstate mcp [--agent <name>]
cstate hook claude-code [--match <regex>] [--wait <seconds>] [--agent <name>]
```

Every server command also takes `--url <url>` and `--token <token>`. Flags win over the environment.

## Rules that matter

- **Run authoring commands from the site root**, the folder with `config.yml`, or pass `--site`. Component names are read from `params.systems` in that file.
- **Agents and CI use `create --input`.** `create` and `draft` without input are interactive and need a terminal.
- **Nothing is published.** `create` and `draft` write one Markdown file. They never commit, push or deploy. Say so to the user.
- **Nothing is overwritten.** Same UTC date and title slug means exit 1. Edit the existing file instead, for example to resolve an incident.
- **Validate before you create.** `validate` prints the path and the Markdown without writing.
- **`dev` is for theme development.** It runs Hugo with `--theme=cstate --themesDir=../..`, which works from the theme repository's `exampleSite`. On a user's own site, use `cstate serve`.
- **Tokens stay out of files.** Use environment variables. Give an agent its own token with the `agent` role. The server URL must be HTTPS; HTTP works for localhost only.
- **A denial is final.** Exit code 0 is the only approval. Do not retry, rephrase or reach the same result another way.

## Which reference to read

| Task | Read |
| --- | --- |
| Write posts, JSON input fields, templates, Hugo passthrough, audience builds, CI | [references/authoring.md](references/authoring.md) |
| `ask`, `page`, `status`, `skills`: setup, roles, exit codes, errors | [references/server-commands.md](references/server-commands.md) |
| Connect a coding agent: MCP server, Claude Code hook, agent skills | [references/agent-integrations.md](references/agent-integrations.md) |

The server itself (install, monitors, tokens, on-call) is in the `cstate-monitorbot` skill. Source: https://github.com/cstate/cstate-cli (branch `v7`).
