# Team access, web console, subscriptions and migrations

Roles, scopes and tokens are in api.md.

## Local sign-in

`MONITORBOT_LOCAL_SIGNIN=true`. Create the first owner while the server is stopped:

```sh
node bin/monitorbot.mjs user set alex --role owner --name "Alex Example" --directory DIR
```

- Let the user type the password. `--password-stdin` reads it from stdin. Length 12 to 1024.
- Username: lowercase letters, digits, `. _ -`, up to 80. Default role `viewer`.
- Also `--member ID` (links an on-call member), `--disabled`, `user disable USER`, `user list`.
- The last active owner cannot be disabled or lowered.
- Session cookie lasts 8 hours. 5 sign-in attempts per minute. `MONITORBOT_SESSION_SECURE` is `true` by default; set `false` only for loopback HTTP.
- Owners can also use `POST /v1/team` `{username, name, role, password, disabled, memberId}`.

## Identity proxy (single sign-on)

| Variable | Meaning |
| --- | --- |
| `MONITORBOT_IDENTITY_PROXY_ENABLED` | turn on |
| `MONITORBOT_IDENTITY_PROXY_SECRET` | 32 or more characters, sent by the proxy as `x-cstate-proxy-key` |
| `MONITORBOT_IDENTITY_PROXY_USERS` | `{"subject":{"name":"...","role":"responder","memberId":"alex"}}` |
| `MONITORBOT_IDENTITY_PROXY_ADDRESSES` | trusted proxy addresses, default `["127.0.0.1","::1"]` |

The proxy sends the signed-in subject in `x-auth-request-user` and must remove that header from client requests. Examples: `examples/access/`. The audit log keeps the last 2000 entries.

## Web console

`MONITORBOT_DASHBOARD=true`, then open `/dashboard/`. Sections: Monitors, Incidents and records, Components, Import, Subscribers (needs subscriptions and control), Metrics (control), On-call, Notifications, Team (local sign-in and admin).

- A token typed into the console stays in page memory only.
- The console can be installed as a web app. It caches the shell, not your data.
- It has no asks or server skills view. The team form does not offer the `agent` role: use `user set --role agent` or the token list.

## Subscriptions

Off by default.

| Variable | Needed for |
| --- | --- |
| `MONITORBOT_SUBSCRIPTIONS_ENABLED=true` | all |
| `MONITORBOT_PUBLIC_SITE_URL` | all (required when on) |
| `MONITORBOT_PUBLIC_ORIGINS` | JSON list of site origins that may sign up |
| `MONITORBOT_SMTP_URL`, `MONITORBOT_EMAIL_FROM` | email |
| `MONITORBOT_VAPID_PUBLIC_KEY`, `MONITORBOT_VAPID_PRIVATE_KEY`, `MONITORBOT_VAPID_SUBJECT`, `MONITORBOT_PUSH_HOSTS` | web push (`vapid-keys` makes keys) |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_FROM` | SMS |

The site theme needs `params.subscriptions.backend` set to the server's public URL. Check the theme documentation.

Public requests:

- `POST /v1/subscriptions` `{email, preferences:{components, events:["incident","maintenance"], recordTypes}}`
- `POST /v1/subscriptions/manage` `{action: get|confirm|update|unsubscribe, token}`
- `POST /v1/subscriptions/push` `{subscription:{endpoint, keys:{p256dh, auth}}, preferences}`

Confirm links last 1 day, manage links 30 days. In dry run no mail is sent and the confirmation message is discarded.

Admin requests (control scope):

| Request | Use |
| --- | --- |
| `GET /v1/subscribers?q=&status=` | list |
| `POST /v1/subscribers` | add `{channel, consent:true, preferences}`. `email` needs `email`, `sms` needs `phone` (international format), and `slack discord teams google-chat webhook` need `targetId` of an outbound hook of that `kind`. |
| `PATCH /v1/subscribers/{id}` | `status` `pending active unsubscribed suppressed` (`active` needs `consent:true`), `preferences` |
| `POST /v1/subscribers/import` | `{csv}` with header `email,status,components,events,recordTypes`, or `{subscribers}`. Up to 10000. Sends nothing. |
| `GET /v1/subscribers/export`, `GET /v1/subscribers/deliveries` | export, delivery state |

Add or activate a person only with real consent. Limits: 10000 subscribers, 10000 queued messages, 5 attempts. A message that fails 5 times stays `failed` for 7 days, then MonitorBot removes it. When the queue is full, publishing never fails: the oldest failed messages are dropped first, then the oldest queued ones, with one log line a minute (`The subscriber delivery queue is full`). A signup then drops failed messages only. If just queued ones remain, it returns 503. Tell the user that dropped notices are not sent again.

## Migrations (history from another system)

```sh
node bin/monitorbot.mjs migrate export-site --directory /path/to/site > history.json
```

| Request | Use |
| --- | --- |
| `GET /v1/migrations/export` | export. `?includeSecrets=true` makes the file a secret. |
| `POST /v1/migrations/preview` `{document}` | check and get a hash |
| `POST /v1/migrations/apply` `{document, expectedHash}` | apply. Refused in dry run. |

- Formats: the canonical `{schemaVersion:1, kind:"cstate-export", records, monitors, samples, subscribers}`, CSV fields `incidentCSV`, `sampleCSV`, `subscriberCSV`, or `{format:"statuspage-incidents", incidents, componentNames?}`.
- Limits: 1000 records, 1000 monitors, 100000 samples, 10000 subscribers.
- Imported monitors start disabled. No notifications are sent.

Back up the state directory before you apply.
