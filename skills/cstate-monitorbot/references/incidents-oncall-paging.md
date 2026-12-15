# Records, on-call, paging, asks and server skills

## Records

| `recordType` | Folder under `content/` |
| --- | --- |
| `incident` (default) | `issues` |
| `experiment` | `experiments` |
| `release-note` | `release-notes` |
| `changelog` | `changelog` |
| `roadmap` | `roadmap` |
| `eval-report` | `evals` |
| `agent-run` | `agent-runs` |
| `decision` | `decisions` |
| `research-note` | `research` |

File name: `content/<folder>/monitorbot-<id>.md`.

Fields (any other field is rejected): `id` (slug), `recordType`, `kind`, `title` (300), `date` (ISO with timezone), `state` (`active`, `completed`, `archived`), `severity` (incident: `notice` default, `disrupted`, `down`; others also `none`), `pin`, `affected` (up to 100 system names), `summary` (2000), `body` (100000), `scheduledStart` and `scheduledEnd` (only `incident` with `kind: "maintenance"`), `resolvedAt`.

### Publish, change, resolve

Records are public. Show the user the exact text first.

```sh
API=http://127.0.0.1:8081
# Preview: the body wraps the record. Nothing is written.
curl -s -H "Authorization: Bearer $MONITORBOT_API_TOKEN" -H 'Content-Type: application/json' \
  -d '{"record":{"title":"API errors","affected":["API"],"severity":"disrupted"}}' $API/v1/records/preview
# Create: the body is the record.
curl -s -H "Authorization: Bearer $MONITORBOT_API_TOKEN" -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: api-errors-1' \
  -d '{"id":"api-errors","title":"API errors","affected":["API"],"severity":"disrupted","body":"We are investigating."}' \
  $API/v1/incidents
# Resolve: send the current revision.
curl -s -H "Authorization: Bearer $MONITORBOT_API_TOKEN" -H 'Content-Type: application/json' \
  -H 'Idempotency-Key: api-errors-2' -H 'If-Match: "1"' -d '{}' $API/v1/incidents/api-errors/resolve
```

- Every write needs `Idempotency-Key` (1 to 100 characters, letters, digits, `_`, `-`). Keys are remembered 24 hours, up to 10000 keys. When the store is full, the oldest keys are dropped and a write never fails for that. A retry with a dropped key counts as a new request.
- `PATCH` and resolve need `If-Match: "<revision>"`. A stale value returns 412. `GET` one record returns it as `ETag`.
- 409 means a duplicate id, a reused key with other content, or an unfinished deployment.
- **Retry an uncertain write with the same key, body and token.** Until a failed deployment succeeds, other record writes are refused.
- `resolvedAt` cannot be before `date`, and cannot change once set.

`examples/agents/record.mjs` prepares a draft offline and publishes only with `--publish`.

## On-call

Set up in this order. All writes need control scope.

1. **Member**, `POST /v1/oncall/members`:

```json
{ "id": "alex", "name": "Alex Example", "email": "alex@example.com",
  "push": { "channel": "ntfy", "url": "https://ntfy.example.com/your-private-topic", "tokenEnv": "NTFY_TOKEN" },
  "preferences": { "shifts": true, "changes": true, "reminders": [60], "longRunning": [30, 60], "phoneCalls": false } }
```

2. **Schedule**, `POST /v1/oncall/schedules`:

```json
{ "id": "primary", "name": "Primary", "members": ["alex"], "start": "2026-01-05T09:00:00Z",
  "timezone": "Europe/Berlin", "rotation": { "unit": "week", "every": 1 },
  "escalations": [ { "afterMinutes": 10, "members": ["alex"] } ],
  "repeat": { "everyMinutes": 15, "count": 3 } }
```

Also: `end`, `rotationHours` (instead of `rotation`), `restrictions` `[{days:["Mon"], start:"09:00", end:"17:00"}]` (up to 28), `exclusions` (up to 366), `overrides` `[{memberId,start,end}]`.

3. **Routes**, `POST /v1/oncall/routes`:

```json
{ "routes": [ { "scheduleId": "primary" } ] }
```

This **replaces the whole list**. Read `GET /v1/oncall` first. Route filters: `monitors`, `affected`, `severities` (`none notice disrupted down`), `kinds`, `timezone`, `restrictions`.

4. **Check** with `POST /v1/oncall/preview` and `GET /v1/oncall/calendar?memberId=&scheduleId=&from=&to=` (range up to 32 days).

### Pages

- A failed check opens a page on the **first** failure, one for **each** matching route. Avoid overlapping routes. A passing check resolves it.
- One open page per monitor stops more pages.
- Manual: `POST /v1/oncall/pages` `{title, scheduleId, id?, monitorId?, detail?, agent?}`.
- `POST /v1/oncall/pages/{id}/acknowledge` (body `{"memberId":"alex"}`) and `.../resolve`. These need respond scope.
- Covers: `POST /v1/oncall/covers` `{scheduleId, requestedBy, memberId, start, end}`, then `.../{id}/accept`.

### Delivery

| Channel | Needs |
| --- | --- |
| Email | `MONITORBOT_SMTP_URL`, `MONITORBOT_EMAIL_FROM` |
| Push | the member's `push.url` (ntfy), optional token in the variable named by `tokenEnv` |
| Phone call | `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM`, member `phone` and `preferences.phoneCalls`. Only for triggered pages. |

In dry run nothing is sent. To test real delivery, go live with the user's consent and page a consenting person.

## Asks and agent pages

An agent asks a person before a risky step.

| Request | Body or query |
| --- | --- |
| `POST /v1/asks` | `title` (200), `detail` (4000), `agent`, `device`, `kind` (`approval` default, `question`), `expiresIn` (1 to 86400 s, default 3600) |
| `GET /v1/asks?state=pending\|all` | list |
| `GET /v1/asks/{id}?wait=55` | long poll, 0 to 55 s |
| `POST /v1/asks/{id}/answer` | `{"decision":"approve"\|"deny","note":"..."}` (respond scope) |
| `POST /v1/pages` | `title`, `detail`, `agent` |

- States: `pending`, `approved`, `denied`, `expired`. Only `approved` permits the action.
- An agent sees only its own asks. It cannot answer. The newest 500 are kept.
- `POST /v1/pages` uses the first route that accepts severity `down` and kind `agent`. Use a route with no `monitors` or `affected` filter, `severities` empty or with `down`, and `kinds` empty or with `agent`. Else it returns 409.
- Each call to `POST /v1/pages` opens a new page. Do not repeat it to retry.
- The web console has no asks view. A person answers in a client that uses this API, such as the cState apps or `cstate answer`.

### Cloud webhook

`MONITORBOT_CLOUD_WEBHOOK_URL` and `MONITORBOT_CLOUD_WEBHOOK_SECRET` (32 or more characters) must be set together. It sends `ask.created`, `ask.answered`, `page.triggered`, `page.resolved` with `X-CState-Signature: sha256=HMAC(secret, body)`. Ask events carry the email addresses of the on-call members, so send them only to a receiver you trust. HTTPS is required except on loopback. Nothing is sent in dry run.

## Coordination and postmortem

- `GET` and `PATCH /v1/responses/{recordId}`: `lead`, `responders`, `task` `{id?, title, assignee, due, status: open|done|cancelled}`, `note`.
- `GET /v1/responses/{recordId}/postmortem` for a resolved incident.

## Maintenance

1. Create a record with `kind: "maintenance"`, `scheduledStart` and `scheduledEnd`.
2. `POST /v1/maintenance` `{recordId, start?, end?, reminders: [1440, 60], automatic: false}`. Reminders are minutes before the start (up to 10, each up to 43200).
3. `GET /v1/maintenance/calendar`.

`automatic: true` lets the server move the record. It does not move in dry run or in `single` mode.

## Server skills

The server holds runbooks for its environment. Every signed-in client reads them. Control scope writes them.

- Variables: `MONITORBOT_SKILLS` (on by default, `off` disables), `MONITORBOT_SKILLS_DIR` (default `<state>/skills`), `MONITORBOT_ENVIRONMENT` (label).
- `GET /v1/skills`, `GET /v1/skills/{slug}`, `PUT /v1/skills/{slug}` with `{"files":[{"path":"SKILL.md","content":"..."}]}`, `DELETE /v1/skills/{slug}`.
- Slug: `a-z0-9-`, up to 64. 1 to 40 files, `SKILL.md` at the root, 256 KB per file, 1 MB per skill, 4 folder levels, no hidden files or symlinks, 200 skills.
- `SKILL.md` frontmatter: `name`, `description`, `metadata.cstate-category` (`incident security deploy monitoring general`), `metadata.cstate-systems` (comma list).
- Writes work in dry run. Never put a secret in a skill.
