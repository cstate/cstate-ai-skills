# cState on iPhone and iPad

The apps are in preview and are not on the App Store. See `../SKILL.md` for availability, connection and pairing.

## Tabs

| Tab | Content |
| --- | --- |
| **Overview** | Open page, open incidents, on call. **+** posts an incident. The gear opens **Settings**. |
| **Monitors** | Swipe right for **Run check**, left for **Pause** or **Enable**. A long press has **Copy Address** and more. A heartbeat monitor shows its **Ping address**. |
| **Incidents** | Filters **All**, **Active**, **Resolved**, **Archived**. Search field. Swipe to update or resolve. |
| **Inbox** | Page alarm, agent asks, cover asks, **Agents** (chats that wait on a paired Mac; needs chat sharing), **To send** (shared files), **Done**, **On call**. |
| **Devices** | Paired Macs and **Skills**. |

The menu at the top left switches the workspace: saved connections, **Local only**, **Sample data demo**, **Add connection**.

## Control a Mac

Open **Devices**, then the Mac.

- **Keep awake**: 30 minutes, 1 hour, 2 hours, 4 hours or no end. Options: with the lid closed, while agents run, keep the display awake.
- **Cooling**: **System**, **Aggressive**, **Maximum**. This shows only if the Mac offers more than one.
- **Power**: **Sleep**, **Restart**, **Shut Down**. Each asks for confirmation.
- **More**: **Agent work**, **Insights**, **Safety limits**, **Display and lock**, **Sensors and details**, **Live Activity**.

**Display and lock** can hold **Sleep Display**, **Wake Display**, **Sleep Display Until Agents Finish**, **Sleep Mac**, **Lock Mac**, **Restart Mac**, **Shut Down Mac** and **Stop cState**. **Stop cState** ends its keep-awake, display and cooling control at once.

**Safety limits** sets when lid-closed mode pauses: a battery level, and **Only allow while plugged in**. Choose **Save safety settings**.

Each action waits for the Mac to confirm it. Read **Last request** on the **Mac controls** screen.

## Agent work

**Devices** > Mac > **Agent work** has **Overview**, **Board**, **Sessions**, **Skills**, **Machine** and **Automations**.

- **Sessions** shows live or recent sessions with tokens and duration.
- **Board** and **Skills** need sharing. It is off by default. Turn on **Chats and skills** (cloud button), or on the Mac **Share chats and skills**.
- With sharing on, chat titles, project names and skill details sync through the user's private iCloud. Messages and skill text are sent when opened.

Ask the user before you suggest sharing. Chat titles can hold private project names.

## Settings

Open the gear in **Overview**.

- **Post from this iPhone**
- **Agent needs you**, **Agent work finished**
- **Heat alerts**, **Alert at N °C**, **After 30 minutes**, **After 60 minutes**
- **Font**, **Text size**, **Increase contrast**
- **Live Activity**, **Language and iOS settings**
- **Skills**
- **Share diagnostics**, **Report a bug or send feedback**, **Privacy policy**

## Notifications

| Alert | Source | When it can arrive |
| --- | --- | --- |
| **You are paged** (action **Acknowledge**) | Server | While the app is open |
| "<agent> asks for approval" (**Approve**, **Deny**) | Server | While the app is open |
| "<Mac> needs attention", "Work finished on <Mac>" | Paired Mac, through iCloud | Also in the background, when iOS allows it |
| Mac "is still hot" | Paired Mac, through iCloud | While the app is open |

- Turn on **Agent needs you** and **Heat alerts** in Settings. Then allow notifications in iOS.
- The two work alerts also need **Share operational agent state** on the Mac (**Settings…** > **Data & iPhone**). It is off by default.
- Heat alerts need **Aggressive** or **Maximum** cooling and a temperature at or above the limit (default 85 °C).

## Widgets and Control Center

- **Workspace status**: what needs attention, which monitors are down, who is on call. Home Screen and Lock Screen. It updates when the app refreshes, so read its time.
- Widgets about a paired Mac: **Mac status**, **Mac battery**, **Mac temperature**, **Mac fan**, **Agent activity**, **Mac power**, **Mac connection**. Edit the widget to set **Computer** and **Show computer name**.
- Control Center (iOS 18 or later): **Inbox**, **Post an incident**.

## Live Activity

It shows one Mac on the Lock Screen and in the Dynamic Island. It does not show incidents.

1. Open **Devices** > Mac > **Live Activity**.
2. Choose **Start Live Activity**.

- Choose a **Primary metric** and up to 4 visible metrics: CPU, Memory, Battery, Agents, Session timer.
- **Start automatically** offers **With a manual keep-awake session** and **When agents are active**. It starts when the user opens cState.
- It updates through iCloud for up to 8 hours.

## Send a file from the phone to a Mac

1. In another app, open the share sheet and choose **Send to cState**. Share one file, image, document (up to 25 MB) or web link.
2. Open cState. Go to **Inbox** > **To send**.
3. Choose **Send to a Mac**, then the Mac. Or choose **Discard**.

An item that is not sent expires after 24 hours. The Mac shows it in **Inbox** under **Received**.

## Skills

**Devices** > **Skills** reads the skills of the server. The iPhone cannot install them. Install a skill from cState on a Mac, where the agents run.

## Siri, Shortcuts and Spotlight

- Actions: **Check status**, **Open cState** (**Overview**, **Monitors**, **Incidents**, **Inbox**, **Devices**), **Post an incident**.
- Phrases: "Check cState status", "What is down in cState", "Post an incident in cState", "New cState incident", "Open cState inbox".
- **Check status** speaks without opening the app. If it says "Open cState once, then ask again.", open the app first.
- **Post an incident** opens the form. The person checks it before publishing.
- Spotlight finds incidents and monitors.

## Deep links

```
cstate-companion://open/overview
cstate-companion://open/monitors
cstate-companion://open/incidents
cstate-companion://open/inbox
cstate-companion://open/devices
cstate-companion://monitorbot?recordId=<incident-id>
```

The last link opens one record. The links carry no token. They work on the iPhone and iPad.
