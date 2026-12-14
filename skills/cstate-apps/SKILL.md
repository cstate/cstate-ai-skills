---
name: cstate-apps
description: Set up and use the cState apps for Mac, iPhone and iPad. Use when the user wants to connect an app to a cState Monitor (MonitorBot) server or a public status page, approve or deny agent asks on the phone, handle on-call pages, incidents and monitors in the app, use the Mac app without a server (Local only), keep a Mac awake or manage cooling, pair an iPhone with a Mac and control it, set up the menu bar, widgets, Live Activities, notifications, the share sheet, Siri shortcuts or deep links, see AI sessions and agent skills in the apps, or troubleshoot any of these. Covers the apps only, not CLI commands, server installation or the status page theme.
---

# cState apps

## Availability: check this first

- The apps are in preview. They are not on the App Store.
- The free download today is [Sleep Switch](https://github.com/mistermantas/macos-sleep-switch). It is a Mac app that keeps a Mac awake.
- Hosted plans that include the apps are not available yet. Do not tell the user to buy a plan or to sign in under **cState account**.
- Sentry integration and security alerts are planned, not shipped.

The steps below need a preview build of the app. Without one, the person answers asks with `cstate answer`, and uses the server dashboard for monitors and incidents.

Requirements: iOS or iPadOS 17 or later. macOS 13 or later (the Mac widget needs macOS 14).

## Rules for you

- You cannot tap on the user's phone. Give exact steps, then wait.
- The user types the access token into the app. Do not ask for the token in chat. Do not print it.
- Make one token for each person and device. Never give an app a token with the `agent` role.

## What needs what

| The user wants | Needs |
| --- | --- |
| Monitors, incidents, on call, agent asks | A cState Monitor server and a token (see `cstate-monitorbot`) |
| To read a public status page | The page address. No token. View only. |
| To see and control a Mac from the iPhone | The same Apple Account on both, iCloud Drive on |
| Keep awake, cooling, AI sessions, local skills | The Mac app only |
| To try the apps without setup | **Open the demo**. Nothing is published. |

## Connect an app to a server

1. Run the server with its API on (see `cstate-monitorbot`). Make a token with a role:

| Role | What the app can do |
| --- | --- |
| `viewer` | Read |
| `responder` | Also approve and deny asks, acknowledge and resolve pages, request and accept cover |
| `editor` | Also post, update and resolve incidents |
| `owner` | Also add, edit, run and pause monitors, and share or delete server skills |

```env
MONITORBOT_API_TOKENS=[{"id":"alex-phone","name":"Alex","role":"editor","memberId":"alex","token":"<32-or-more-random-characters>"}]
```

`memberId` links the token to an on-call member. Without it, **Request cover** fails. This list replaces `MONITORBOT_API_TOKEN`, so keep every token in it. Restart the server after a change.

2. In the app, choose **Add connection**.
   - iPhone: on the first screen, or in the menu at the top left.
   - Mac: on the first screen, or with the button at the foot of the sidebar (**Add Connection…**).
3. Enter **Name**, **Address** and **Access token**. Choose **Connect**.

Address rules:

- The app adds `https://` when the address has no scheme.
- `http://` works only for `localhost`, `127.0.0.1` and `::1`. On a phone, `localhost` is the phone, so an iPhone needs HTTPS.
- Do not put a user name, password, `?query` or `#fragment` in the address. The app does not follow redirects.
- With no token, the app reads the public status page, view only.
- The token stays in the Keychain of that device. Enter it on each device.

## Agent asks on the phone

Send the ask with `cstate ask` (see `cstate-ask-approval`). Know these limits.

**The apps show the title, the agent name, the device name and `--detail`, all in full.** They cannot add a note.

- Put the action, target and environment in the title. Put the exact command or the longer text in `--detail`.
- An older app build does not show `--detail`. If the person does not see it, they update the app or run `cstate asks --json`.

**The apps do not alert the person while closed.** The iPhone app creates the alert when it reads the server, which happens while it is open. The Mac app posts no alerts.

- When you send an ask, tell the user: "Open cState and go to Inbox."

To answer on iPhone: **Inbox**, then **Approve** or **Deny**. On Mac: **Inbox** in the sidebar. An iPhone alert has a **Deny** action. It also has **Approve** when the title is up to 100 characters on one line and the ask has no `--detail`. A push alert from a cState account has **Deny** only. Only asks from the selected connection show.

## Pages and on call

- An open page shows a **You are paged** card in **Overview** and **Inbox**. Choose **Acknowledge**, then **Resolve**.
- Do not rely on the app to wake a person. Give each on-call member an email or push destination on the server.
- **On call** (a row in **Overview** and **Inbox**; a sidebar pane on Mac) shows shifts and cover. **Request cover** takes **From** and **Until**. A teammate chooses **Accept**.
- A cover request from the app goes to one schedule only. With more than one schedule, use the CLI or API.

## Incidents and monitors

- Post: **+** opens **New post**. Choose **Incident**, **Maintenance** or **Announcement**. Fill in **Title**, **Message** and **Affects**. Choose **Publish**.
- Later: **Post an update**, **Resolve incident** (maintenance: **Mark completed**), **Reopen**, **Archive**.
- Monitors: **Run check**, **Pause**, **Enable**. Adding and editing need the `owner` role. Types: HTTP, TCP, Ping, Heartbeat.
- With **Post from this iPhone** off in Settings, the iPhone only reads.
- Team roles, alert rules, status page options and tokens are set on the server, not in the app.

## Mac without a server (Local only)

Choose **Use without a status page** on the first screen, or **Local only** in the connection menu.

- Mac keeps **Inbox**, **AI**, **Skills**, **Devices**, **This Mac** and **Settings**.
- iPhone keeps **Inbox** and **Devices**.
- Add a server later with **Add connection**.

## Pair an iPhone with a Mac

1. Sign in to the same Apple Account on the iPhone and the Mac.
2. Turn on iCloud Drive on both.
3. Open cState on the Mac and leave it running.
4. On the iPhone, open **Devices** and choose **+** (**Add a device**). The Mac shows in about a minute. There is no code. **Look again** checks now.

Windows and Linux computers are not supported yet.

To control the Mac, open it in **Devices**: **Keep awake**, **Cooling**, **Power** (**Sleep**, **Restart**, **Shut Down**) and **Display and lock**. Controls depend on the Mac and its build.

- The Mac must be awake, online and running cState. The phone cannot wake a sleeping Mac.
- **Sleep** pauses agent work. **Restart** and **Shut Down** stop it. Ask the user before you suggest them.
- To remove a Mac: on a Mac, **Settings…** > **Data & iPhone** > **Manage Macs…** > **Remove**. This does not erase the Mac.

## Troubleshooting

| What the user sees | What to do |
| --- | --- |
| "Use an HTTPS URL without embedded credentials. HTTP is available for localhost." | Fix the address (rules above). |
| "Access expired. Update this connection’s API token." | Edit the connection and enter **New access token**. |
| "This connection cannot perform that action." | The role is too low. An `agent` token does not work in the app. |
| "This token is not linked to an on-call member." | Add `memberId` to the token. |
| "The record changed on the server. Refresh and reopen it before retrying." | Refresh, open the record again, then retry. |
| "The server returned HTTP 429. Refresh before retrying." | The server allows 120 requests a minute per client address. Clients behind one proxy share it. Raise `MONITORBOT_API_RATE_LIMIT`. |
| "Dry run. The server publishes nothing." | The server has `TESTMODE=true`. Set `TESTMODE=false` only after a dry run succeeds and the user approves going live (see `cstate-monitorbot`). |
| No **+** or **Resolve incident** | Needs `editor` or `owner`, **Post from this iPhone** on, and a server connection. |
| "The inbox needs a MonitorBot connection." | The connection has no token. Add one. |
| No alert for an ask or a page | Open the app. The preview apps get no push from a self-hosted server. |
| No Mac on the iPhone | Check Apple Account, iCloud Drive and that cState runs on the Mac. Then **Look again**. |
| Mac shows **Not reachable** | The Mac sleeps, is offline or cState is closed. |
| No Settings button on iPhone in **Local only** | Switch to **Sample data demo**, open the gear in **Overview**, change the setting, then switch back. |

For problems with the iCloud link, the iPhone has **Share diagnostics** under **Settings** > **Devices**.

## More detail

- [references/iphone-ipad.md](references/iphone-ipad.md): tabs, Mac control, agent work, notifications, widgets, Live Activities, share sheet, Siri and deep links.
- [references/mac.md](references/mac.md): menu bar, panes, shortcuts, This Mac, keep awake, cooling, AI sessions, agent skills, settings.
