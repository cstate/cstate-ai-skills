---
name: cstate
description: Start here for anything about cState, the status page project (cstate.app, github.com/cstate). Explains what the parts are (status page generator, cState CLI, cState Monitor / MonitorBot, widgets and embeds, Mac, iPhone and iPad apps, hosted plans), which are released, and which cState skill to use. Use when the user asks what cState can do, wants to set cState up, or mentions cState without naming a part.
---

# cState

cState makes status pages for users and teams, and the tools around them. The status page is static: Markdown files, built with Hugo, hosted anywhere.

## Parts

| Part | What it is | Availability | Skill |
| --- | --- | --- | --- |
| Status page (theme) | Hugo generator for public status pages, JSON API, feeds, badges | Open source, MIT. Stable 6.0.2, preview v7-r1. | `cstate-status-page` |
| CLI (`cstate`) | Writes posts, runs Hugo, talks to cState Monitor | Open source. v7 from GitHub; npm has 1.0.0. | `cstate-cli` |
| cState Monitor (MonitorBot) | Self-hosted checks, incidents, on-call, agent asks, team skills | Open source. v7 on the `v7` branch. | `cstate-monitorbot` |
| Widgets and embeds | Status card, notice, badge, support panels | Widgets open source. Support panels not public yet. | `cstate-embeds` |
| Apps | Mac, iPhone and iPad | Preview. Not on the App Store. | `cstate-apps` |
| Hosted plans | Private pages, hosted checks, apps for teams | In development. Early access only. | `cstate-cloud` |

Agent behaviour skills, for agents that work in a project that uses cState:

| Skill | Use |
| --- | --- |
| `cstate-ask-approval` | Ask a human before a risky action |
| `cstate-page-oncall` | Page the person on call |
| `cstate-status` | Check health before and after risky work |
| `cstate-post-update` | Write a status update and get it approved |
| `cstate-skills` | Load the team's runbooks from the server |
| `cstate-incident-first-response` | First 15 minutes of an incident |
| `cstate-postmortem-draft` | Blameless postmortem draft |
| `cstate-safe-deploy` | Deploy with checks, rollback and approval |
| `cstate-secret-leak-response` | Leaked key or token |

If a skill named here is not installed, add it: `npx skills add cstate/cstate-ai-skills --skill <name>`.

## Pick a path

| The user wants | Do |
| --- | --- |
| A status page | `cstate-status-page`: start from https://github.com/cstate/example |
| To post an incident or maintenance | `cstate-cli` (files) or `cstate-post-update` (with approval) |
| Automatic checks that open incidents | `cstate-monitorbot`, then publish to the status page |
| Approvals on the phone for a coding agent | cState Monitor, then `cstate-cli` (`ask`, `mcp`, `hook`) |
| Status inside their app or docs | `cstate-embeds` |
| A private page today | Self-host and put a sign-in in front (Cloudflare Access, host password, basic auth or VPN) |

## Do not promise what does not exist

- Sentry integration and security alerts are planned, not shipped.
- Hosted plans cannot be bought yet. Early access: hello@cstate.app.
- The apps are in preview. The free Mac download today is Sleep Switch (https://github.com/mistermantas/macos-sleep-switch).
- A status page alone does not check anything. Checks need cState Monitor or another monitor.

Availability changes. For prices and current state, read https://cstate.app/pricing/ and https://cstate.app/llms.txt.

## Sources

- Website and docs: https://cstate.app , https://cstate.app/docs/
- Code: https://github.com/cstate/cstate , https://github.com/cstate/cstate-cli , https://github.com/cstate/monitorbot , https://github.com/cstate/html-embed
