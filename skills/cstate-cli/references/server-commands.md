# Server commands: ask, page, status, skills

These talk to a **cState Monitor (MonitorBot) v7 server** that you or your team run. They do not talk to a hosted cState account.

## Contents

- [Setup](#setup)
- [`status`](#status)
- [`ask`, `asks`, `answer`](#ask-asks-answer)
- [`page`](#page)
- [`skills`](#skills)
- [Errors](#errors)

## Setup

```sh
export CSTATE_URL=https://status-api.example.com   # HTTP only for localhost
export CSTATE_TOKEN=<token with the agent role>
export CSTATE_AGENT="Claude Code"                  # optional default for --agent
```

There is no config file. The URL must not hold credentials, a query or a fragment.

On the server, give the agent its own token (at least 32 random characters):

```env
MONITORBOT_API_TOKENS=[{"id":"claude-code","name":"Claude Code","token":"<random>","role":"agent"},{"id":"phone","name":"Alex","token":"<other random>","role":"responder"}]
```

| Role | Can |
| --- | --- |
| `agent` | Create asks and pages, read its own asks, `status` and skills |
| `responder`, `editor` | Also read all asks and answer them |
| `owner` | Also push and remove skills |

## `status`

```sh
cstate status [--json]
```

```text
cState MonitorBot API 1.1
Signed in as: Claude Code (agent)
Mode: live
Checks: idle
Last run: 2026-12-01T10:00:00.000Z, 12 checked, 1 failed, 0 skipped
Failed: checkout-api
```

Exit 0 means the status was read. It does not mean healthy: read `Mode` and `Failed`. `Mode: dry run` means the server publishes nothing and delivers no pages.

## `ask`, `asks`, `answer`

A script or agent asks, a human answers in the cState app, through the server API or with `cstate answer`.

```sh
cstate ask "git push origin main (3 commits)" --detail "Release notes are in CHANGELOG.md" --agent "Claude Code" --wait
```

- Title: up to 200 characters. `--detail`: up to 4000. **The cState apps show only the title, agent and device**, so put the command or the action and target in the title.
- The apps alert for a new ask only while they run, so also tell the user in the chat that an ask waits, with its title.
- Put the title before `--wait`, or give `--wait` a number. Default wait is 600 seconds.
- Without `--wait` the command prints the ask id and exits 0. **That exit 0 is not an approval.**
- With `--wait` the ask expires when the wait ends, so a late answer cannot approve something nobody waits for. `--expires` sets another lifetime (default 3600 without `--wait`, maximum 86400).
- `--json` prints `{"decision": "approved|denied|expired|timeout", "note": ..., "ask": {...}}`.

| Exit code | Meaning (with `--wait`) | Do |
| --- | --- | --- |
| 0 | Approved | Do exactly what you described. Read the note; it can hold a condition. |
| 2 | Denied | Stop. Report the note. |
| 3 | Expired or no answer | Stop. Say that nobody answered. |
| 1 | Error | Stop. Report the error. |

```sh
cstate asks [--all] [--json]                  # pending asks; an agent token sees only its own
cstate answer <id> approve|deny --note "..."  # for humans and tests; an agent token cannot answer
```

## `page`

Pages the person on call now, through the server's on-call schedule and escalation. A page can wake someone.

```sh
cstate page "Checkout API returns 500 after deploy" --detail "Started 14:02 UTC. Rolled back once." --agent "Claude Code"
```

The output gives the page id, status and recipients. No recipients means nobody is on call: tell the user at once. HTTP 409 means no on-call route accepts agent pages; the route needs no monitor filter and `kinds` empty or containing `agent`.

## `skills`

The server holds the team's agent skills (runbooks) for its environment. A skill is a folder with `SKILL.md` and optional text files.

```sh
cstate skills [--json]                 # slug, name, category, systems, short checksum
cstate skills show <slug> [--json]     # --json includes every file
cstate skills pull <slug> [--to claude|codex|agents|<dir>] [--project] [--force] [--json]
cstate skills pull --all [--to ...]
cstate skills push <folder> [--slug <slug>] [--json]   # owner token
cstate skills rm <slug> [--json]                       # owner token
```

| `--to` | Folder | With `--project` |
| --- | --- | --- |
| `claude` (default) | `~/.claude/skills/<slug>` | `./.claude/skills/<slug>` |
| `codex` | `~/.codex/skills/<slug>` | `./.codex/skills/<slug>` |
| `agents` | `~/.agents/skills/<slug>` | `./.agents/skills/<slug>` |
| a directory | `<dir>/<slug>` | not accepted |

- `pull` verifies paths and the checksum before it writes. A local folder with other content is left alone and the exit code is 1. `--force` replaces the whole folder.
- `push` replaces the skill on the server. Hidden files are left out. Limits: 1 to 40 UTF-8 text files, 256 KB each, 1 MB total, 4 path levels, no symlinks.
- Front matter keys `metadata.cstate-category` (`incident`, `security`, `deploy`, `monitoring`, `general`) and `metadata.cstate-systems` (comma-separated monitor ids or names) control how a skill is listed.

## Errors

| Message starts with | Cause |
| --- | --- |
| `Set CSTATE_URL` / `Set CSTATE_TOKEN` | Not configured |
| `CSTATE_URL must use HTTPS` | Plain HTTP to a host that is not localhost |
| `cState server is unreachable` | Network, DNS, TLS or the server is down. The health of the services is unknown. |
| Server message with 401 or 403 | Wrong token, or the role cannot do this |
| `unknown command 'ask'` | The old npm 1.0.0 CLI is installed |
