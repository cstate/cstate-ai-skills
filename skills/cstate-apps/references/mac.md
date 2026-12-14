# cState on Mac

The apps are in preview and are not on the App Store. See `../SKILL.md` for availability, connection and pairing.

cState is a menu bar app. Closing its windows leaves it running. Some controls depend on the Mac and on the build. If a control is missing, it is not available there.

## Window and shortcuts

Sidebar: **Overview**, **Inbox**, **Monitors**, **Incidents**, **On call**, **AI**, **Skills**, **Devices**, **This Mac**, **Settings**. The **Go** menu opens panes with Command-1 and up.

| Shortcut | Action |
| --- | --- |
| Command-K | **Go to…** (panes, monitors, incidents, actions) |
| Command-N | **New Incident…** |
| Shift-Command-N | **New Monitor…** |
| Command-R | **Refresh** |
| Command-F | **Find…** |
| Command-[ | **Back** |
| Control-Command-S | **Toggle Sidebar** |
| Command-, | **Settings…** (app settings window) |

The sidebar **Settings** pane is the workspace settings. **Settings…** is the app settings window. **Inbox** has asks, pages, cover, **Agents** (waiting chats) and **Received** (files from the iPhone).

## Menu bar

- The first item says what needs attention.
- **Open cState…**, **Post an incident…**, **Add Monitor…**
- **This Mac**: **Open This Mac…**, **Keep This Mac Awake**, **Manual Duration**, **Awake Mode**, **Sleep Display**, **Cooling**, **Keep Awake for Agents**, **Sleep Until Agents Finish**, **Sleep Mac When Agents Finish**, **Shut Down Mac When Agents Finish**, **Insights…**
- **Network**, **My status**, **AI**, **Settings…**, **Refresh Status**, **Quit cState**

**Post an incident…** shows only with permission to write.

The same submenu has two repair tools. **Fix Audio Crackling…** restarts the Mac audio service and needs an administrator password. **Use Post-Quantum SSH…** edits the user's SSH configuration after a confirmation. Do not suggest either one unless the user has that problem.

## This Mac pane

- **Keep this Mac awake**, **Also with the lid closed**, **Keep the display awake**
- **Sleep display**, **Cooling**
- Readings: CPU, memory, storage, battery, power, temperature, fans

Restart and shut down are not in this pane.

## Keep awake

- **Manual Duration**: **Indefinitely**, preset times, or **Custom…** up to 23 hours 59 minutes.
- Lid-closed mode needs one approval: **Set Up Lid-Closed Mode…**, then allow it in System Settings.
- Lid-closed safety (**Settings…** > **Safety**): it stops at or below a battery level (default 11%) and by default runs only on external power.

A running Mac with the lid closed needs open air. Never suggest it for a Mac in a bag.

## Cooling

Profiles: **System Control**, **Aggressive**, **Maximum**. Fan control needs **Install Cooling Helper…** once, with approval in System Settings. cState can stop a keep-awake session when the Mac gets too hot.

## Agents

cState detects these agents: Codex, Claude Code, Hermes, OpenCode, Gemini CLI, Antigravity CLI, GitHub Copilot, Aider, Goose, Cursor Agent, Grok CLI, Amp, Factory Droid, Augment Code, Qwen Code, Pi.

- **Keep Awake for Agents**: the Mac stays awake while agents run.
- **Sleep Until Agents Finish**: the display sleeps now and wakes when agents finish.
- **Sleep Mac When Agents Finish** and **Shut Down Mac When Agents Finish**: act after all agents finish.
- **Settings…** > **Automation** > **Run custom commands on agent transitions** runs shell commands for **When agents start** and **When agents finish**. The commands get `CSTATE_EVENT` (`agents_started` or `agents_finished`), `CSTATE_AGENTS` and `CSTATE_SESSION_COUNT`.

Ask the user before you suggest a shut down or a custom command.

## AI pane

| Tab | Content |
| --- | --- |
| **Agents** | Running agents and sources. Codex can need **Connect** for access. |
| **Sessions** | Live or all sessions. A Codex session opens its chat. |
| **Board** | Codex chats in groups, with filters. **Open in Codex**, **Move to** another lane. |
| **Automation** | Keep awake, sleep or shut down when work ends, diagnostics. |

## Agent skills

**Skills** in the sidebar has **Team**, **Server**, **Staff picks** and **This Mac**.

- **Server** shows the skills of the connected cState Monitor server. See the `cstate-skills` skill.
- **Team** needs a hosted account, which is not available yet.
- **This Mac** reads `~/.claude/skills`, `~/.codex/skills` and `~/.agents/skills`.
- **Install**, **Update** or **Install again** writes to the agent the user picks. A replaced copy goes to the Trash.
- **Share a skill** to a server needs the `owner` role. Limits: text files only, 40 files, 256 KB each, 1 MB total.

Read a skill before you install it. It is instructions that an agent will follow.

## App settings

**Settings…** has these tabs.

| Tab | Main items |
| --- | --- |
| **Appearance** | **Show cState in** (**Dock**, **Menu bar**), **Sidebar**, **Skills**, **Increase contrast**, **Font**, **Text size**, menu bar icon |
| **General** | Default session duration, start at login |
| **Automation** | Keep awake for agents, custom commands, detection diagnostics |
| **Safety** | Lid-closed limits, cooling |
| **Data & iPhone** | Local history, **Manage Macs…**, **Share chats and skills**, **Share operational agent state**, **Include Codex chat titles**, **Include Codex project labels** |

Sharing settings for chats, titles and labels are off by default. Keep them off unless the user wants that data on the iPhone.

## Widget and notifications

- The Mac widget is **Workspace status** (small or medium, macOS 14 or later).
- The Mac app posts no notifications. Watch the menu bar, or use the iPhone or server alerts.
