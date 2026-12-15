---
name: cstate-monitorbot
description: Install, configure, operate and integrate cState Monitor (MonitorBot), the self-hosted Node.js monitoring server of the cState status page project. Use when a task names cState Monitor or MonitorBot, a repository holds its files (monitorbot.json, MONITORBOT_* variables), or the user wants automatic checks that open incidents on a cState page. Covers checks (HTTP, API, TCP, UDP, ping, DNS, SSL, heartbeat), publishing incidents to a cState site, dry run and going live, on-call and paging, agent asks, server skills, email, SMS and push subscriptions, importers from other monitoring services, remote workers, public metrics, team roles and tokens, the web console, the HTTP API and CLI. Do not use for other monitoring products, or only to write posts on a cState page.
---

# cState Monitor (MonitorBot)

MonitorBot is a Node.js server. It runs checks, writes incident Markdown into a cState (Hugo) site, pages the person on call, and serves an HTTP API and a web console. The status page stays static, so a MonitorBot failure does not take the page down.

## Get the v7 code

These instructions describe v7 (package version `1.1.0-dev.0`) on the `v7` branch. `main` is older (`1.0.0`).

```sh
git clone --branch v7 https://github.com/cstate/monitorbot.git
cd monitorbot
npm ci
node -p "require('./package.json').version"   # expect 1.1.0-dev.0 or later
node bin/monitorbot.mjs help
```

If the version is older, or `bin/monitorbot.mjs` is missing, the checkout does not hold these features. Stop and tell the user. Do not invent commands.

```sh
grep -q closeDryRunPages response/oncall.js && grep -q site.expirationThresholdDays monitors/sslMonitor.js && grep -q failedAt response/subscribers.js && grep -q makeDeliveryRoom api/store.js && echo current || echo old
```

If it prints `old`, the checkout has known faults. Read "Older checkouts" in [references/troubleshooting.md](references/troubleshooting.md) first and ask the user to update.

Requirements: Node.js 20 or later (24 recommended, 22 supported), the system `ping` tool for ping checks, Git for the `git` publisher.

If this skill and the source disagree, trust the source: `api/openapi.json`, `monitoring/catalog.js`, `config/`, `api/server.js`.

## Safety rules

1. **Keep dry run on until the user approves going live.** Live mode publishes public pages and sends notifications to people.
2. **Write `TESTMODE=true` or `TESTMODE=false`, nothing else.** Only `false` turns live mode on. An older checkout also goes live on `0`, `no` or a typo.
3. **Confirm the mode on the running server** with `GET /v1/status` (field `dryRun`). `doctor` reads the settings on disk, not the running process.
4. **Keep tokens, passwords and webhook URLs out of Git, monitor files, records and server skills.** Git history is permanent, records are public, and every signed-in client can read skills. Use `.env` (mode 0600), a secret store, or the `tokenEnv` and `passwordEnv` keys.
5. **Do not print secrets.** Do not echo `.env`, tokens or heartbeat URLs into chat or logs.
6. **Treat heartbeat URLs as passwords.** The URL alone can mark a failed job as healthy.
7. **Keep the API on `127.0.0.1`.** For remote use, put HTTPS in front of it, because tokens travel in request headers.
8. **Give each client the smallest role.** Give an AI agent the `agent` role. It can ask and page, and it cannot approve.
9. **An ask is approved only when its state is `approved`.** `pending`, `denied` and `expired` all mean no.
10. **Do not page real people to test.** Dry run records the notification and sends nothing.
11. **Run one process per state directory, and back the directory up.** Do not edit state files while the server runs.
12. **Ask the user first** before you go live, publish a record, page, message subscribers, or apply an import or migration.

## Workflow

1. **Find out:** where MonitorBot runs, which cState site it publishes to, how that site is built, and who must be notified.
2. **Install and initialise** an operator directory outside the repository.
   ```sh
   node bin/monitorbot.mjs init ../monitorbot-operator
   node bin/monitorbot.mjs start --directory ../monitorbot-operator
   ```
   `init` turns on dry run, the API and the console, and creates a random API token.
3. **Add monitors.** Use `monitors[]` in `monitorbot.json`, or the API, or an importer.
4. **Run each check in dry run** (`POST /v1/monitors/{id}/run`) and read the result. A disabled monitor is skipped: `enable` it first.
5. **Choose the publisher** and confirm its output path with `POST /v1/records/preview`.
6. **Set up on-call** if a failed check must reach a person.
7. **Go live** after the user agrees. Set `TESTMODE=false`, restart, check `dryRun: false`, watch the first runs.
8. **Add integrations** one at a time.

The Hugo build is separate. MonitorBot writes source files. Your host or CI must rebuild the site.

## Key decisions

| Decision | Choose |
| --- | --- |
| Run method (`RUNNING_METHOD`) | `cron` for a long-running server. `single` for an external scheduler or CI (no API). `server` for API only (no scheduled checks). |
| Monitor definitions | `monitors[]` for new installs: it is validated. `config/config.js` groups are legacy and ship example monitors that you must remove. |
| Publisher (`DEPLOYMENT_METHOD`) | `local` if MonitorBot shares a disk with the site. `git`, `github` or `gitlab` for a Git-built site. `ftp` only if nothing else works: it is unencrypted. |
| Sign-in | API tokens for scripts. Local sign-in or an identity proxy for people. |

## Where to read

| Read | For |
| --- | --- |
| [references/install-and-deploy.md](references/install-and-deploy.md) | commands, npm scripts, env vars, publishers, Docker, systemd, CI, go live |
| [references/monitors.md](references/monitors.md) | check types and keys, heartbeats, pause and disable, remote workers, importers, uptime |
| [references/incidents-oncall-paging.md](references/incidents-oncall-paging.md) | records, automatic incidents, on-call, pages, asks, maintenance, postmortems, server skills |
| [references/api.md](references/api.md) | roles and scopes, endpoints, limits, `control.js`, JavaScript client |
| [references/integrations.md](references/integrations.md) | alert receivers, mail, webhooks, Slack, chat, X, upstreams, components, public metrics |
| [references/team-and-subscriptions.md](references/team-and-subscriptions.md) | tokens, sign-in, web console, subscribers, migrations |
| [references/troubleshooting.md](references/troubleshooting.md) | anything that fails or behaves unexpectedly |

## Related skills

To use a running server from another project, read `cstate-ask-approval`, `cstate-page-oncall`, `cstate-status`, `cstate-skills`, `cstate-post-update` and `cstate-cli`.
