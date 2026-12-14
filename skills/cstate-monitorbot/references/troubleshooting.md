# Troubleshooting

Start with `GET /v1/status`, the server log and `doctor`. Back up the state directory before you touch it.

| Symptom | Cause and action |
| --- | --- |
| Nothing is published | Dry run is on (`dryRun: true`), or publisher variables are missing. |
| It published when you expected dry run | `TESTMODE` is not `1`, `true`, `yes` or `on`, or the JSON file has `testMode:false`. Set `TESTMODE=true` and restart. Tell the user what was published. |
| `doctor` fails `apiToken` or `environment` | Expected with `MONITORBOT_API_TOKENS` only, or without a `.env` file. |
| 503 `Outbound event queue is full.`, failed checks not recorded or paged | See "Full queue". |
| 409 `A previous deployment is unfinished.` | See "Unfinished deployment". |
| 412 on update or resolve | Read the record again and send its revision in `If-Match`. |
| A write returns `replayed` or `dryRun: true` after going live | The idempotency key was used before. Use a new key for a new write. |
| Every SSL check fails, the log says successful | `sslMonitor` in the JSON file has no `expirationThresholdDays`. Add `14`. |
| A monitor stays idle after `resume` | It has `enabled:false`. Use `enable`. |
| A file edit to a monitor has no effect | It was edited, enabled or disabled through the API or console. The stored copy wins. Change it with `PATCH /v1/monitors/{id}`. |
| 409 `A monitor run is already in progress.` | Wait and retry. |
| 409 `No paging route accepts this page.` | Add a route with no `monitors` or `affected` filter, open to severity `down` and kind `agent`. Check time restrictions. |
| Two pages for one failure | Two routes match. Narrow one. |
| A monitor is down and nobody was paged | An open page for it exists (maybe from dry run), no route matches, or the queue is full. Resolve the old page. The next failed check pages again. |
| 403 `Principal cannot perform this action.` | The token lacks the scope (api.md). |
| 403 `Browser-origin requests are not enabled.` | A browser on another origin called the API. For sign-up routes set `MONITORBOT_PUBLIC_ORIGINS`. |
| 429 | Rate limit. Slow down or raise `MONITORBOT_API_RATE_LIMIT`. |
| Ping checks fail | The system `ping` tool is missing, or the network blocks ICMP. Use a TCP check. |
| Startup refuses the state directory | Another process owns it (`process.lock`, stale after 10 s). Stop the other process. |
| `Unfinished state write; inspect api-state.json.tmp` | Stop the server. Keep a copy of both files. Keep the valid JSON as `api-state.json`, remove the `.tmp`, start again. |

## State directory

`MONITORBOT_STATE_DIR` (default `./.monitorbot`) holds `api-state.json`, `incident_state.json`, `process.lock` and, by default, `skills/`. It contains private data. Keep it out of the public site and out of Git.

## Full queue

An outbound target keeps failing. Its events stay queued.

1. Fix or remove that target in `MONITORBOT_OUTBOUND_HOOKS`. Fixing the receiver alone does not retry events that already failed 5 times.
2. If other non-Slack targets remain, or you want the failed target back: ask the user, stop the server, back up the state directory, and remove the stuck items from the `events` array in `api-state.json`.
3. Start the server. Give every target an `events` list.
4. Run the affected monitors and confirm that results are stored.

## Unfinished deployment

The publisher failed after the server saved the intent. All other record writes wait.

1. Fix the publisher (path, token, branch, network).
2. Send the **same** request again: same `Idempotency-Key`, body, path and token. For an API write, the key is the last part of `pending.key` in `api-state.json`. For a hook or alert write, send the same event again.
3. If that is impossible: ask the user. Stop the server, back up, check whether the file reached the site, then set `pending` to `null`.
