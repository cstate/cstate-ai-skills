# Install and deploy

## Commands

Run as `node bin/monitorbot.mjs <command>`.

| Command | Does |
| --- | --- |
| `init [directory] [--json]` | creates `monitorbot.json` and `.env`. Never overwrites. |
| `start --directory DIR` | starts the server with `DIR` as working directory |
| `doctor --directory DIR` | checks the setup, prints JSON, exits 1 if a check fails |
| `service --directory DIR [--platform darwin\|win32\|linux] [--json]` | writes a service file and prints the commands to register it. Registers nothing. |
| `user set\|disable\|list ... --directory DIR` | manages local sign-in users. Stop the server first. |
| `import PROVIDER --file export.json [--apply]` | imports monitors (see monitors.md) |
| `migrate export-site --directory SITE` | exports the history of a cState site |
| `mail --source ID [--file message.eml]` | sends one message to a mail source. Reads stdin without `--file`. |
| `worker [--once]` | runs a remote worker |
| `vapid-keys` | prints new Web Push keys |
| `slack-test --directory DIR` | posts one test message to the Slack webhook |
| `demo` | local demo (see below) |

npm scripts: `npm start` (`node index.js`), `npm run setup` (init), `npm run doctor`, `npm run control`, `npm run import`, `npm run demo`, `npm test`, `npm run test:package`, `npm run test:acceptance`. Pass arguments after `--`, for example `npm run doctor -- --directory DIR`.

## First install

```sh
npm ci
node bin/monitorbot.mjs init ../monitorbot-operator
node bin/monitorbot.mjs doctor --directory ../monitorbot-operator
node bin/monitorbot.mjs start --directory ../monitorbot-operator
```

`init` writes:

- `monitorbot.json`: `{"runningMethod":"cron","checkInterval":30000,"monitors":[]}`
- `.env` (mode 0600): `MONITORBOT_CONFIG`, `MONITORBOT_STATE_DIR`, `MONITORBOT_API_ENABLED=true`, `MONITORBOT_DASHBOARD=true`, a random `MONITORBOT_API_TOKEN`, `MONITORBOT_API_HOST=127.0.0.1`, `MONITORBOT_API_PORT=8081`, `TESTMODE=true`, `DEPLOYMENT_METHOD=local`

The console is at `http://localhost:8081/dashboard`. Keep the operator directory out of Git.

### Limits of `doctor`

- Checks: `node`, `configuration`, `environment` (a `.env` file in the directory), `apiToken` (`MONITORBOT_API_TOKEN` of 32 or more characters), `publishing`, and `slackWebhook` when set.
- With `MONITORBOT_API_TOKENS` only, `apiToken` fails. Without a `.env` file (Docker, systemd), `environment` fails.
- Its `dryRun` field only tests `TESTMODE !== 'false'`. It is wrong for `TESTMODE=0` and for `testMode:false` in the JSON file. Use `GET /v1/status`.

## Run methods

| `RUNNING_METHOD` | Behavior |
| --- | --- |
| `cron` (default) | runs all checks at start, then each at its `interval` or `checkInterval`. Runs never overlap. |
| `single` | runs all checks once, sends one batch of queued notifications, exits. A down service does not change the exit code: only execution or publishing errors do. Cannot be used with the API. |
| `server` | API only. Needs `MONITORBOT_API_ENABLED=true`. No scheduled checks. |

In `single` mode, escalations and notifications move only when the next run starts. Maintenance reminders, ask expiry, upstream polls and metric polls do not run.

In `server` mode, a missed heartbeat raises no alarm unless something triggers a run.

## Configuration

The server loads `.env` from its working directory.

- `MONITORBOT_CONFIG=/path/monitorbot.json`: JSON over the built-in defaults. The example HTTP and DNS monitors are removed. The merge is shallow: an object you supply (`sslMonitor`, `incidentMessages`) replaces the whole default object.
- Without it, `config/config.js` applies. It contains example monitors. Replace them.

| Key | Env override | Default |
| --- | --- | --- |
| `testMode` | `TESTMODE` | `true` |
| `runningMethod` | `RUNNING_METHOD` | `cron` |
| `checkInterval` (ms) | `CHECK_INTERVAL` | `30000` with a JSON file, `5000` with `config.js` |
| `deployment.method` | `DEPLOYMENT_METHOD` | `local`. A `deployment` object in the JSON file wins over the variable. |
| `initialDelay` | none | `2` failures before an incident |
| `escalationThreshold` | none | `5` failures before severity `down` |
| `incidentMessages.initial\|escalated\|resolved` | none | built-in English text with `{{type}}` and `{{site.name}}` |

Monitor keys are in monitors.md.

### Server variables

| Variable | Meaning |
| --- | --- |
| `MONITORBOT_STATE_DIR` | state directory, default `./.monitorbot` |
| `MONITORBOT_API_ENABLED` | turns the API on |
| `MONITORBOT_API_HOST`, `MONITORBOT_API_PORT` | bind address |
| `MONITORBOT_API_RATE_LIMIT` | requests per minute per client IP, default 120 |
| `MONITORBOT_API_TOKEN` or `MONITORBOT_API_TOKENS` | API access (api.md) |
| `MONITORBOT_DASHBOARD` | serves the web console at `/dashboard/` |

Feature variables are listed in the reference for each feature.

## Publishers

| `DEPLOYMENT_METHOD` | Variables | Notes |
| --- | --- | --- |
| `local` | `LOCAL_CSTATE_PATH` | the site checkout. A relative path starts at the working directory; an absolute path such as `/srv/status-site` also works. Writes outside it or through a symlink are refused. |
| `git` | `LOCAL_CSTATE_PATH` (a checkout), `GIT_REMOTE`, `GIT_BRANCH` | commits only the written file ("Automated incident update") and pushes |
| `github` | `GITHUB_REPOSITORY` (`owner/name`), `GITHUB_BRANCH`, `GITHUB_TOKEN`, optional `GITHUB_API_URL` | HTTPS API, no checkout |
| `gitlab` | `GITLAB_REPOSITORY`, `GITLAB_BRANCH`, `GITLAB_TOKEN`, optional `GITLAB_API_URL` | default `https://gitlab.com/api/v4/` |
| `ftp` | `FTP_HOST`, `FTP_USER`, `FTP_PASSWORD`, `FTP_REMOTE_PATH` | plain FTP, password sent unencrypted |

MonitorBot writes only `content/{issues,experiments,release-notes,changelog,roadmap,evals,agent-runs,decisions,research}/*.md` and `data/monitorbot/{components,metrics,upstreams}.json`.

## Docker

`docker compose up -d --build` uses `.env`, listens on `127.0.0.1:8081`, mounts `./config` read-only and keeps state in the `monitorbot-state` volume at `/data`.

- Put `TESTMODE=true` in `.env` first. Set `MONITORBOT_API_ENABLED=true` and a token if you need the API.
- To use a JSON file, put it in `./config/` and set `MONITORBOT_CONFIG=/app/config/monitorbot.json`.
- For `local` or `git` publishing, also mount the site checkout and set `LOCAL_CSTATE_PATH`.

## Services and CI

- User service: run `service`, then run the commands it prints.
- Linux system service: follow `examples/systemd/`.
- Scheduled CI: `examples/github-monitor.yml` and `examples/gitlab-monitor.yml` use `single` mode and cache the state directory. They are **live** (`TESTMODE=false`). Review them before you enable them.
- Never run a CI schedule and a long-running server on the same state directory.
- A monitor on the same host as the watched service cannot report a total host failure. Run it elsewhere.

## Demo

`npm run demo` needs Hugo and a cState theme checkout at `../../cstate` or `MONITORBOT_THEME_ROOT`. Ports start at `MONITORBOT_DEMO_PORT` (default 8135). Options: `MONITORBOT_DEMO_SIGNIN`, `MONITORBOT_DEMO_WORKERS`. It publishes for real into a temporary site.

## Dry run and live

| Action | Dry run |
| --- | --- |
| Checks and API runs | run |
| Records and incidents | returned with `dryRun:true`, not stored, not published |
| Outbound webhooks, Slack alerts, subscriber and on-call messages | not sent |
| On-call pages and asks | stored, nobody is notified |
| Server skill writes | **saved** |
| Migration apply | refused |
| Maintenance automation | does not advance |

## Go live

1. Test every monitor in dry run.
2. Set the publisher variables. Preview a record path.
3. Fix failing monitors, then resolve every open on-call page (`GET /v1/oncall`, then `POST /v1/oncall/pages/{id}/resolve`). A page opened in dry run blocks a new page for the same monitor, so a real outage pages nobody.
4. Get the user's approval.
5. Set `TESTMODE=false` exactly. Restart.
6. Check `GET /v1/status` shows `"dryRun": false`.
7. Use new idempotency keys. A key used in dry run returns the dry-run answer again for 24 hours.
8. Watch the first runs and the first published file, then the Hugo build.
