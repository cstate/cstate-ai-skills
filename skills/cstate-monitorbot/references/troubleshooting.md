# Troubleshooting

Start with `GET /v1/status`, the server log and `doctor`. Back up the state directory before you touch it.

| Symptom | Cause and action |
| --- | --- |
| Nothing is published | Dry run is on (`dryRun: true`; only `TESTMODE=false` turns it off), or publisher variables are missing. |
| It published when you expected dry run | `TESTMODE` is `false`, or it is unset and the JSON file has `testMode:false`. Set `TESTMODE=true` and restart. Tell the user what was published. |
| `doctor` fails `apiToken` or `environment` | Expected with `MONITORBOT_API_TOKENS` only, or without a `.env` file. |
| The log says `The outbound queue is full` | One receiver keeps failing. See "Full queue". |
| The log says `The idempotency journal is full` | More than 10000 writes and webhook runs came in within 24 hours. The oldest keys were dropped. A retry with a dropped key counts as a new request, so check for a duplicate record (409) before you retry. |
| The log says `The subscriber delivery queue is full` | Email or push delivery keeps failing. Fix the transport (`MONITORBOT_SMTP_URL`, push keys), then read `GET /v1/subscribers/deliveries`. Dropped notices are not sent again. |
| 409 `A previous deployment is unfinished.` | See "Unfinished deployment". |
| 412 on update or resolve | Read the record again and send its revision in `If-Match`. |
| A write returns `replayed` or `dryRun: true` after going live | The idempotency key was used before. Use a new key for a new write. |
| A monitor stays idle after `resume` | It has `enabled:false`. Use `enable`. |
| A file edit to a monitor has no effect | It was edited, enabled or disabled through the API or console. The stored copy wins. Change it with `PATCH /v1/monitors/{id}`. |
| 409 `A monitor run is already in progress.` | Wait and retry. |
| 409 `No paging route accepts this page.` | Add a route with no `monitors` or `affected` filter, open to severity `down` and kind `agent`. Check time restrictions. |
| Two pages for one failure | Two routes match. Narrow one. |
| A monitor is down and nobody was paged | An open page for it exists, or no route matches. Resolve the old page. The next failed check pages again. |
| 403 `Principal cannot perform this action.` | The token lacks the scope (api.md). |
| 403 `Browser-origin requests are not enabled.` | A browser on another origin called the API. For sign-up routes set `MONITORBOT_PUBLIC_ORIGINS`. |
| 429 | Rate limit. Slow down or raise `MONITORBOT_API_RATE_LIMIT`. |
| Ping checks fail | The system `ping` tool is missing, or the network blocks ICMP. Use a TCP check. |
| Startup refuses the state directory | Another process owns it (`process.lock`, stale after 10 s). Stop the other process. |
| `Unfinished state write; inspect api-state.json.tmp` | Stop the server. Keep a copy of both files. Keep the valid JSON as `api-state.json`, remove the `.tmp`, start again. |

## State directory

`MONITORBOT_STATE_DIR` (default `./.monitorbot`) holds `api-state.json`, `incident_state.json`, `process.lock` and, by default, `skills/`. It contains private data. Keep it out of the public site and out of Git.

## Full queue

An outbound target keeps failing. The queue holds 1000 events, and the oldest events of that target are dropped. Checks, paging and publishing continue.

1. Fix or remove that target in `MONITORBOT_OUTBOUND_HOOKS`, then restart. Do not edit `api-state.json`.
2. Tell the user that dropped events, and events that already failed 5 times, are not sent again.

## Unfinished deployment

The publisher failed after the server saved the intent. All other record writes wait.

1. Fix the publisher (path, token, branch, network).
2. Send the **same** request again: same `Idempotency-Key`, body, path and token. For an API write, the key is the last part of `pending.key` in `api-state.json`. For a hook or alert write, send the same event again.
3. If that is impossible: ask the user. Stop the server, back up, check whether the file reached the site, then set `pending` to `null`.

## Older checkouts

A checkout has these faults if `grep -q closeDryRunPages response/oncall.js` fails. The SSL row also applies if `grep -q site.expirationThresholdDays monitors/sslMonitor.js` fails, the subscriber row if `grep -q failedAt response/subscribers.js` fails, and the journal row if `grep -q makeDeliveryRoom api/store.js` fails. Ask the user to update it (`git pull`, `npm ci`, restart).

After the update, only `TESTMODE=false` is live. A server that ran live with `0`, `no` or `off` returns to dry run and stops publishing and paging: set `TESTMODE=false` and check `GET /v1/status`.

| Fault | Until it is updated |
| --- | --- |
| `0`, `no` or a typo in `TESTMODE` turns live mode on, and `doctor` can report dry run for a live server. | Write `true` or `false` only. Trust `GET /v1/status`. |
| A dead outbound webhook fills the queue. Failed checks are then not stored or paged, and writes return 503 `Outbound event queue is full.` | Set `events` on every target. To recover: fix or remove the target, then, with the user's consent, stop the server, back up, and remove its items from `events` in `api-state.json`. |
| A page opened in dry run blocks the real page. | Resolve every open page before go-live. |
| A JSON `sslMonitor` block without `expirationThresholdDays` fails every SSL check. | Add `14`. |
| Writes and signed webhook runs return 503 `Idempotency capacity reached; retry after older entries expire.` once 10000 keys are held. | Wait up to 24 hours for keys to expire, or update. Send nothing in a loop. |
| Failed subscriber messages are never removed. At 10000 queued, publishing returns 503 `Subscriber delivery queue is full.` | Fix the mail or push transport. To recover, with the user's consent: stop the server, back up, and remove the items with `status: "failed"` from `subscriberMessages` in `api-state.json`. |
| The `expirationThresholdDays` of one SSL monitor, for example from the console, is ignored. Only the global value counts. | Set the global `sslMonitor.expirationThresholdDays`. |
