# Integrations

Variables that hold lists are one line of JSON. Keep real URLs and secrets in the server environment only. Test each integration in dry run, then confirm real delivery with the user. Provider behavior was not tested for this skill.

## Alert receivers (other tools open incidents here)

`MONITORBOT_ALERT_SOURCES=[{"id":"infra","kind":"alertmanager","component":"API","severity":"disrupted"}]`

- `id`: `a-z0-9-`, up to 35. `severity`: `notice`, `disrupted` (default), `down`.
- `kind`: `alertmanager`, `grafana`, `pagerduty`, `google-cloud`, `datadog`, `generic`, `updown`, `better-stack`, `uptimerobot`, `hetrixtools`, `pingdom`, `checkly`, `new-relic`, `site24x7`, `dynatrace`, `jira`.
- Endpoint: `POST /v1/integrations/{id}/events` with a write-scope bearer token. Up to 100 alerts per request.
- `generic` body: `{"id":"outage-1","ok":false,"title":"API failure"}`. Send the same `id` with `ok:true` to recover.
- `datadog` template: `{"cycle":"$ALERT_CYCLE_KEY","transition":"$ALERT_TRANSITION","title":"$ALERT_TITLE"}`.
- Payload templates for several tools: `examples/integrations/`.

## Mail

`MONITORBOT_MAIL_SOURCES=[{"id":"vendor-mail","component":"API","publish":false,"allowResolve":false,"severity":"disrupted"}]`

- `POST /v1/mail/{source}` with `Content-Type: message/rfc822`, or `node bin/monitorbot.mjs mail --source vendor-mail --file message.eml` (needs `MONITORBOT_API_TOKEN`, `MONITORBOT_API_URL`).
- With `publish:false` (default) you get a preview. Keep it until the user trusts the source.
- The header `X-CState-Action` is `update` (default) or `resolve`. `resolve` needs `allowResolve:true` and a known incident thread.
- The mail needs a plain-text body. Attachments and HTML are not published.

## Inbound hooks (CI and Git events)

```json
[{"id":"deploys","kind":"generic","secret":"<32+ chars>","actions":["record.create"],"recordTypes":["release-note"],"affected":["API"]}]
```

Set it as `MONITORBOT_INBOUND_HOOKS`. Endpoint: `POST /v1/hooks/{id}`. `actions`: `record.create`, `monitor.run`. `monitors` limits runs and is required for Git kinds, with `repository` and `ref`.

| `kind` | Proof |
| --- | --- |
| `generic` | `X-CState-Timestamp` (seconds, within 300 s), `X-CState-Delivery`, `X-CState-Signature: sha256=HMAC(secret, "<timestamp>.<delivery>." + rawBody)` |
| `github` | `X-Hub-Signature-256`, push events |
| `gitlab` | `X-Gitlab-Token`, `Push Hook` events |

Generic body: `{"action":"record.create","record":{...}}`.

## Outbound hooks

```json
[{"id":"ops","url":"https://hooks.example.com/cstate","secret":"<32+ chars>","events":["record.published","monitor.state.changed"]}]
```

Set it as `MONITORBOT_OUTBOUND_HOOKS`.

- Events: `record.published`, `monitor.state.changed`, `monitor.run.completed`.
- `kind`: omit or `webhook` (signed with the same HMAC headers as above), `slack`, `discord`, `teams`, `google-chat` (the URL is the secret), `x` (`tokenEnv`, `events:["record.published"]`).
- HTTPS only, no credentials in the URL. Nothing is queued in dry run.

**Set `events`.** A target without it (except Slack) gets every event, including one for each run. Keep `monitor.run.completed` out unless you need it.

A non-Slack event is tried 5 times and then stays in the queue. The queue holds 1000 events. When it is full, the oldest event of the target with the longest backlog is dropped, and the log says so once. Checks, paging and publishing continue. See "Full queue" in troubleshooting.md.

## Slack alerts

Set `MONITORBOT_SLACK_WEBHOOK_URL` to an incoming webhook, and `MONITORBOT_PUBLIC_SITE_URL` for links. Test with `node bin/monitorbot.mjs slack-test --directory DIR`: it posts a real message. By default it sends state changes and published records. Failed sends retry up to 8 times, then drop. An invalid URL turns Slack off and does not stop checks.

## Slack app (commands)

- Variables: `MONITORBOT_SLACK_ENABLED`, `MONITORBOT_SLACK_SIGNING_SECRET`, `MONITORBOT_SLACK_TEAM_ID`, `MONITORBOT_SLACK_APP_ID`, `MONITORBOT_SLACK_USERS={"U0EXAMPLE":{"memberId":"alex","scopes":["read","write","control"]}}`.
- Manifest: `examples/slack/manifest.json`. Slack calls `/v1/slack/commands` over public HTTPS.
- `/cstate help|list|create|maintenance|update|resolve|ack|lead|responders|task|done|note|cover`. `help` and `list` need read, `ack` and `cover` need control, the others write.

## Upstream status

Collect the status of services you depend on.

- `MONITORBOT_UPSTREAM_SOURCES`: `[{id, name, kind: cstate|statuspage|rss|atom, url, publicURL?, component?, componentId?, label?, statusMap?, public, maxAgeSeconds}]`
- `MONITORBOT_UPSTREAM_POLL_SECONDS` (0 or at least 60), `MONITORBOT_UPSTREAM_AUTO_PUBLISH`
- `GET`/`POST /v1/upstreams`, `POST /v1/upstreams/collect` (`{id?}`), `POST /v1/upstreams/publish`
- Writes `data/monitorbot/upstreams.json`. Theme setting: `params.upstreamComponents: true`.
- States: `ok`, `notice`, `disrupted`, `down`, `unknown`.

## Components

`GET /v1/components`, then `POST /v1/components/sync` `{"systems":[{"name","category","link"}]}` (optional). It publishes `data/monitorbot/components.json`. Theme setting: `params.monitorBotComponents: true`.

## Public metrics

Only series marked `public` are published, to `data/monitorbot/metrics.json`. Theme setting: `params.publicMetrics: true`. Up to 100 series and 5000 points.

| Request | Body |
| --- | --- |
| `POST /v1/metrics` | `{"schemaVersion":1,"series":[{id,title,unit,public,intervalSeconds,staleAfterSeconds,source,points:[{at,value}]}]}` |
| `POST /v1/metrics/from-monitors` | `{"series":[{"id":"web-latency","monitorId":"website","kind":"latency","title":"Latency","public":true}]}`; `kind` `latency` or `availability` |
| `POST /v1/metrics/collect` | `{id?, from?, to?}` |
| `POST /v1/metrics/publish` | `{}` |

External sources: `MONITORBOT_METRIC_SOURCES` with `kind` `prometheus`, `pingdom`, `datadog` or `new-relic` and, as the kind needs, `url`, `query`, `checkId`, `tokenEnv`, `bearerTokenEnv`, `apiKeyEnv`, `appKeyEnv`, `accountId`, `valueField`, `labels`, `resolution`, `value`, `unit`, `scale`, `title`, `public`, `intervalSeconds`, `staleAfterSeconds`, `windowSeconds`. Polling: `MONITORBOT_METRIC_POLL_SECONDS` (0 or at least 30), `MONITORBOT_METRIC_AUTO_PUBLISH`.

Check the theme's own documentation for its `params` settings.
