# Monitors

## Define monitors

Put them in `monitors[]` in `monitorbot.json`, or send them to `POST /v1/monitors` (one object, or `{"monitors":[...]}`).

```json
{
  "runningMethod": "cron",
  "checkInterval": 60000,
  "monitors": [
    { "id": "website", "name": "Website", "type": "http", "url": "https://www.example.com" },
    { "id": "api-health", "name": "API", "type": "api", "url": "https://api.example.com/health",
      "auth": { "type": "bearer", "tokenEnv": "PROBE_API_TOKEN" }, "expectStatus": "200-299",
      "assertions": [ { "type": "json", "path": "status", "value": "ok" } ] },
    { "id": "database-port", "name": "Database port", "type": "tcp", "host": "db.example.com",
      "portConfig": { "port": 5432 } },
    { "id": "gateway", "name": "Gateway", "type": "ping", "host": "gw.example.com" },
    { "id": "dns-a", "name": "DNS", "type": "dns",
      "dnsConfig": { "host": "example.com", "recordType": "A", "expectedValue": "192.0.2.10" } },
    { "id": "cert", "name": "Certificate", "type": "ssl", "url": "https://www.example.com", "interval": 3600000 },
    { "id": "echo", "name": "UDP service", "type": "udp", "host": "udp.example.com",
      "udpConfig": { "port": 9000, "payload": "ping", "expect": "pong" } }
  ]
}
```

## Common keys

| Key | Rule |
| --- | --- |
| `id` | required, unique, `a-z0-9-`, up to 80 characters |
| `name` | required, up to 200 characters. It is also the affected system name in incidents. |
| `type` | `http`, `api`, `heartbeat`, `ping`, `tcp`, `udp`, `dns`, `ssl`. Aliases: `website`, `cron`, `port`. |
| `enabled` | boolean |
| `interval` | **milliseconds**, 1000 or more |
| `timeout` | **milliseconds**, up to 300000 |
| `workers` | up to 20 worker ids. Not for heartbeat. |
| `diagnostics` | `body` (boolean), `headers` (up to 30 names), `maxBodyLength` (1 to 16384, default 4096), `retentionDays` (1 to 30, default 7), `maxSamples` (1 to 1000, default 100) |
| `outputMode`, `record` | what a failure publishes (see below) |

## Types

| Type | Keys | Default timeout |
| --- | --- | --- |
| `http`, `api` | `url` (http or https, no credentials), `method` (`GET HEAD POST PUT PATCH DELETE OPTIONS`), `query`, `headers`, `body`, `auth`, `expectStatus`, `assertions`, `followRedirect` (false), `maxRedirects` (5) | 15000. Response limit 2 MiB. |
| `tcp` | `host` or `url`, `portConfig.port` | 15000 |
| `udp` | `host` or `url`, `udpConfig` `{port, payload, expect, encoding}`, `family: 6` for IPv6. A reply is required. | 5000 |
| `ping` | `host` or `url`. Needs the system `ping` tool. | 5000 |
| `dns` | `dnsConfig` `{host, recordType, expectedValue, servers}`. `recordType`: `A AAAA MX TXT CNAME NS SRV PTR SOA CAA`. All expected values must be present. | 5000, 2 tries |
| `ssl` | `url` or `host` (port from the URL, else 443) | fixed 15000 |
| `heartbeat` | see below | none |

There are no database, disk or memory checks. Files with those names in `monitors/` are not wired in.

### HTTP authentication and assertions

- `auth.type`: `bearer` (`tokenEnv` or `token`), `apiKey` (`name`, default `X-API-Key`; `tokenEnv` or `token`), `basic` (`username`; `passwordEnv` or `password`). Prefer the `Env` keys.
- `expectStatus` (default 200): a code, a range `"200-299"`, or a list of up to 30.
- `assertions`: `type` is `status`, `responseTime`, `body`, `header` (with `name`) or `json` (with `path`, for example `data.items[0].state`).
- `operator`: `equals` (default), `notEquals`, `contains`, `notContains`, `exists`, `notExists`, `lessThan` (default for `responseTime`), `greaterThan`. `caseSensitive: false` applies to `contains` and `notContains`.
- Redirects are not followed by default, so a 301 fails a check that expects 200.

### SSL

The expiry threshold is `expirationThresholdDays` on the monitor (the console field "Warn before expiry (days)"). Without it, the global `sslMonitor.expirationThresholdDays` applies, then 14. A value that is not a number of 0 or more is ignored. A connection error makes a `disrupted` incident. A certificate near expiry makes a `notice`.

In a JSON file, an `sslMonitor` object replaces the built-in one. Without `expirationThresholdDays`, the threshold is 14.

### Legacy groups

`config/config.js` uses `httpMonitor.urls`, and `sslMonitor`, `dnsMonitor`, `portMonitor`, `pingMonitor`, `apiMonitor`, `udpMonitor`, `heartbeatMonitor` with `.sites`. These entries are not validated. A missing `id` becomes `<group>-<position>`. A `timeout` on the group itself is ignored. Set it on each monitor, in milliseconds.

## What a failure does

- An incident is written after `initialDelay` failures in a row (2). It becomes `down` at `escalationThreshold` (5). A passing check resolves it.
- On-call pages do **not** wait. They open on the first failed check (see incidents-oncall-paging.md).
- `outputMode` (global), `outputModes.<type>` or the monitor's `outputMode` selects the result: `incident` (default), any record type, `announcement` or `maintenance`. An unknown value means `incident`.
- `record` sets `id`, `title`, `kind`, `state`, `severity`, `pin`, `summary`, `resolvedTitle`, `resolvedSummary`.

## Change monitors

| Action | API | Effect |
| --- | --- | --- |
| run | `POST /v1/monitors/{id}/run` | one check now. Skips paused and disabled monitors. |
| pause, resume | `.../pause`, `.../resume` | temporary. Survives restart. |
| enable, disable | `.../enable`, `.../disable` | changes the definition |
| edit | `PATCH /v1/monitors/{id}` | `id` and `type` cannot change |
| clone | `.../clone` with `{"id":"new","name":"..."}` | copy starts disabled, heartbeat gets a new secret |
| archive, restore | `DELETE` or `.../archive`, `.../restore` | history stays, open incidents stay, restore starts disabled |

- `resume` does not start a monitor with `enabled:false`. Use `enable`. This applies to imported, cloned and restored monitors.
- Changes through the API or console live in the state directory. After an edit, enable or disable of a monitor defined in a file, the stored copy wins and later file edits have no effect.
- An edit during a run returns 409. Retry.
- Secrets read back as `[redacted]`. Sending `[redacted]` in an edit keeps the old value. `GET /v1/monitors/export?includeSecrets=true` returns real values: handle that file as a secret.

## Heartbeats

A job calls MonitorBot. Silence means failure.

```json
{ "id": "nightly-backup", "name": "Nightly backup", "type": "heartbeat",
  "period": 86400, "grace": 3600, "secret": "REPLACE_ME" }
```

- `period` and `grace` are in **seconds**. `secret` needs 32 or more characters: generate it, for example with `openssl rand -hex 32`.
- Optional: `schedule` (cron expression) with `timezone`, and `maxRuntime` (seconds).
- URL: `/v1/heartbeats/{id}/{secret}` plus optional `/start`, `/success` or `/fail`. `GET`, `HEAD` and `POST` work. No bearer token. Without an action it means success.
- `GET /v1/monitors/{id}/heartbeat` returns the path (control scope).

```sh
curl -fsS "https://monitor.example.com/v1/heartbeats/nightly-backup/$HEARTBEAT_SECRET/success"
```

The job must reach the server. Expose only the paths that need it through your HTTPS proxy.

## Remote workers

A worker runs checks from another location and reports to the main server.

- Server: `MONITORBOT_WORKERS=[{"id":"eu-1","location":"Example region","token":"<32+ chars>"}]`. Monitor: `"workers":["eu-1"]`.
- Worker host: set `MONITORBOT_COORDINATOR_URL` (HTTPS, or loopback), `MONITORBOT_WORKER_ID`, `MONITORBOT_WORKER_TOKEN`, then `node bin/monitorbot.mjs worker` (`--once` for one pass).
- Environment variables named in a monitor (`tokenEnv`) must exist on the worker.
- A worker is offline after 60 s without contact. A monitor shows unknown after the longer of 60 s or two intervals.
- One worker runs each check, in turn. There is no quorum between workers.
- Switching between local and worker checks returns 409 while an incident cycle is open.

## Import from other services

Providers: `pingdom`, `uptimerobot`, `better-stack`, `uptime-kuma`, `hetrixtools`, `sentry`, `oh-dear`.

```sh
node bin/monitorbot.mjs import uptimerobot --file export.json --out preview.json
MONITORBOT_API_URL=http://127.0.0.1:8081/ node bin/monitorbot.mjs import uptimerobot --file export.json --apply
```

- Other options: `--organization`, `--base-url`, `--file -` for stdin.
- Without `--file`, a live fetch uses `MONITORBOT_IMPORT_TOKEN`. `uptime-kuma` needs a file.
- `--apply` needs `MONITORBOT_API_TOKEN` with control scope.
- Imported monitors start **disabled**. Duplicates are skipped. Heartbeats get new secrets, so update each job's URL. Then `enable` each monitor.
- `--out` refuses to overwrite a file.
- API: `GET /v1/imports`, `POST /v1/imports/preview` with `{"source":"...","export":{...}}`, then `POST /v1/monitors` with `{"monitors":[...]}`.

| Provider | Monitor kinds read |
| --- | --- |
| Pingdom | HTTP, ping, TCP, UDP, DNS |
| UptimeRobot | HTTP, keyword, ping, TCP, heartbeat |
| Better Stack | status, expected status code, keyword, keyword absence, ping, TCP, UDP, DNS, heartbeat |
| Uptime Kuma | HTTP, keyword, JSON query, ping, port, DNS, push |
| HetrixTools | website, ping, service, heartbeat |
| Sentry | cron monitors only |
| Oh Dear | HTTP, ping, TCP |

Read the preview. Unsupported items do not import.

## Uptime and latency

`GET /v1/monitors/{id}/uptime?from=&to=` (also `/metrics`) takes ISO times, default last 24 hours. Samples are kept 30 days, up to 50000 per monitor. Gaps longer than 1 hour are not counted.
