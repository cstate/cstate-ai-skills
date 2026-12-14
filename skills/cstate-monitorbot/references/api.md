# HTTP API, CLI and client

Turn on with `MONITORBOT_API_ENABLED=true`. The API starts only if there is a token, local sign-in or an identity proxy. The schema is at `GET /v1/openapi.json` and in `api/openapi.json`. Send `Authorization: Bearer <token>`.

## Tokens, scopes and roles

- `MONITORBOT_API_TOKEN` (32 or more characters): scopes `read`, `write`, `control`. No `admin`, so it cannot manage the team.
- `MONITORBOT_API_TOKENS` replaces it:

```json
[ { "id": "ops", "name": "Operator", "token": "<32+ random chars>", "role": "owner" },
  { "id": "bot", "token": "<32+ random chars>", "role": "agent" },
  { "id": "ci", "token": "<32+ random chars>", "scopes": ["read", "write"] } ]
```

| Role | Scopes |
| --- | --- |
| `owner` | read, write, respond, control, admin |
| `editor` | read, write, respond |
| `responder` | read, respond |
| `viewer` | read |
| `agent` | agent |

`write` and `control` also satisfy `respond`. Anyone who can respond can also use `agent` routes.

## Endpoints by scope

| Scope | Endpoints |
| --- | --- |
| read (GET) | `/v1/status`, `/v1/openapi.json`, `/v1/records`, `/v1/records/{id}`, `/v1/incidents`, `/v1/incidents/{id}`, `/v1/monitors`, `/v1/monitors/{id}/uptime`, `/v1/monitors/{id}/metrics`, `/v1/components`, `/v1/oncall`, `/v1/oncall/calendar`, `/v1/imports`, `/v1/metrics`, `/v1/workers`, `/v1/responses/{id}`, `/v1/responses/{id}/postmortem`, `/v1/maintenance/calendar` |
| write | `POST`/`PATCH` records and incidents, `/v1/incidents/{id}/resolve`, `/v1/records/preview`, `/v1/components/sync`, `/v1/maintenance`, `/v1/integrations/{id}/events`, `/v1/mail/{source}` |
| respond | `/v1/asks/{id}/answer`, `PATCH /v1/responses/{id}`, writes to `/v1/oncall/pages...` and `/v1/oncall/covers...` |
| agent | `/v1/asks`, `/v1/asks/{id}`, `/v1/pages`, `GET /v1/status` |
| control | monitor definitions and changes (`POST /v1/monitors`, `GET`/`PATCH`/`DELETE /v1/monitors/{id}`, `run pause resume enable disable clone archive restore`, `/v1/monitors/export`, `/v1/monitors/{id}/heartbeat`), `/v1/imports/preview`, `/v1/oncall/members`, `schedules`, `routes`, `preview`, writes to `/v1/metrics...`, `/v1/subscribers...`, `/v1/migrations...`, `/v1/upstreams...`, `PUT`/`DELETE /v1/skills/{slug}` |
| admin | `/v1/team`, `/v1/team/audit` |
| any signed-in | `GET /v1/skills`, `GET /v1/skills/{slug}` |

Session routes: `POST /v1/auth/login`, `GET /v1/auth/me`, `POST /v1/auth/logout`.

## Without a bearer token

| Path | Protection |
| --- | --- |
| `GET /v1/public/capabilities`, `GET /v1/auth/capabilities` | none |
| `/v1/subscriptions`, `/v1/subscriptions/manage`, `/v1/subscriptions/push` | origin allow list, mail tokens |
| `/v1/heartbeats/{id}/{secret}[/{action}]` | secret in the URL |
| `/v1/hooks/{id}` | signature (integrations.md) |
| `/v1/slack/commands` | Slack signature |
| `/v1/workers/pull`, `/v1/workers/results` | worker token |
| `/dashboard/` | static files. Data still needs sign-in. |

## Behavior

- `GET /v1/status` returns `apiVersion`, `dryRun`, `running`, `lastRun`, `scopes`, `principal`, `recordTypes`, `capabilities`.
- Browser requests from another origin get 403. Call the API from a server or script.
- One monitor run at a time: a second returns 409.
- Rate limit: `MONITORBOT_API_RATE_LIMIT`, 120 per minute per client IP.
- Body limits: 128 KiB JSON; 10 MiB for monitor add, import, metrics, migrations and subscriber import; 2 MiB mail; 3 MiB skill upload; 32 KiB worker results; 8 KiB login and team.

## `control.js`

```sh
export MONITORBOT_API_TOKEN=...                  # control.js does not read .env
export MONITORBOT_API_URL=http://127.0.0.1:8081/ # default; HTTPS for remote
node control.js status          # or: npm run control -- status
```

| Command | Arguments |
| --- | --- |
| `status`, `monitors`, `records`, `oncall`, `monitor-export` | none |
| `create`, `preview` | JSON file or stdin. `preview` needs `{"record":{...}}`. |
| `update` | `ID FILE` |
| `resolve` | `ID` |
| `run`, `pause`, `resume`, `enable`, `disable`, `uptime`, `monitor-show`, `archive`, `restore` | `ID` |
| `monitor-edit`, `monitor-clone` | `ID FILE` |
| `request` | `METHOD v1/path [body.json]` |

Set `MONITORBOT_REVISION` for `update` and `resolve`. Set `MONITORBOT_REQUEST_ID` for every write. Without it each call gets a random key, and a retry is not recognised.

## JavaScript client

`client.js` exports `MonitorBotClient({ url, token })` with `request(route, {method, body, revision, requestId})`, `status`, `records`, `create`, `update`, `resolve`, and `monitor(id, "run"|"pause"|"resume")`.
