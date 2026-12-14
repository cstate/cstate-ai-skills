---
name: cstate-status-page
description: Create, configure, write, customise and deploy a status page made with cState, the open-source Hugo status page generator (github.com/cstate/cstate). Covers install (example repository, git submodule, Docker), config.yml, systems and categories, incidents and maintenance, v7 operational records, metrics, languages, colours, custom HTML, the admin panel, the read-only JSON API, RSS, Atom, calendar, SVG badges and hosting. Use when a project has cState (a themes/cstate folder or a Hugo config with the cstate theme) or the user wants a cState status page. Not for other Hugo themes or general Hugo work. To show cState status on another website or app, use cstate-embeds.
---

# cState status page

cState is a Hugo theme. You write Markdown, Hugo builds a static site, and any static host serves it. It has no database and no login. It does not check services. A person or a monitor writes the incidents.

## Find the version first

| Version | Source | Minimum Hugo | Check in `themes/cstate` |
| --- | --- | --- | --- |
| 6.0.2 (stable) | branch `master`, tag `6.0.2` | 0.80.0 | No `data/record_sections.yml` |
| v7-r1 (preview) | tag `v7-r1` | 0.158.0 | Has `data/record_sections.yml`, no `layouts/index.calendar.ics` |
| v7 source (unreleased) | branch `v7` | 0.158.0 | Has `layouts/index.calendar.ics` |

- The example repository https://github.com/cstate/example uses 6.0.2.
- **[v7]** in these files means v7-r1 and later. **[v7 branch]** means branch `v7` only.
- `cStateVersion` in `/index.json` is `7.0.0-r1` for both v7-r1 and branch `v7`. Check the files.
- For a new page, use 6.0.2 unless the user wants a v7 feature or the preview.

## Workflow

1. Find the version.
2. Get a site: [install and deploy](references/install-and-deploy.md).
3. Edit `config.yml`. Start from the shipped `exampleSite/config.yml`: [config](references/config.md).
4. Replace the demo content. Keep the `_index.md` files: [content](references/content.md).
5. Preview with `hugo serve`. Build with `hugo`. The output is `public/`.
6. Check the result:
   ```bash
   hugo && jq '{summaryStatus, systems: [.systems[] | {name, status}]}' public/index.json
   ```
7. Commit, push and deploy only when the user asks. Then check the live `/index.json`.

## Rules that agents get wrong

Status:

1. An incident changes the status only with all of these: front matter `section: issue`, `resolved: false`, and `severity` set to `notice`, `disrupted` or `down`. A file in `content/issues/` is not enough.
2. `affected` values must equal `systems[].name`, with the same case. A wrong name changes the top banner but leaves the system green.
3. To end an incident, set `resolved: true` and `resolvedWhen`. Do not delete the file.
4. An unresolved incident changes the status at once, also with a future `date`. For planned work, use `informational: true`, `pin: true` and no `resolved` key until the work starts.
5. The site is static. Status, feeds and badges change only after a new build and deploy.

Config:

6. Keep `dateFormat` and `incidentPostsPerPage`. The build fails without them.
7. Set switches explicitly. An omitted `enableUptimeHistogram` or `enableCustomHTML` is off, even where an example comment says the default is `true`.
8. Every system `category` must exist in `params.categories`. If not, the homepage hides the system.
9. A system gets its own page and badge after its first incident. On branch `v7`, its histogram needs that page too. To create them now, add `content/affected/<slug>/_index.md`.
10. To change the language, set both `locale` and `defaultContentLanguage`.
11. [v7] Most languages miss many strings, which show as empty text. Add them: [customisation](references/customisation.md).
12. [v7 branch] The default `modern` skin does not use `brand`, `down` and the other colour keys for the header or status banner. Override the CSS variables.

Safety:

13. The pages, JSON and feeds are public. Never write secrets, customer data or internal host names in content or config.
14. cState has no login. For a private page, put access control of the host in front of every path. Hosted private pages are not available yet.

## Minimal incident

`content/issues/2026-01-15-api-errors.md`:

```yaml
---
title: API errors
date: 2026-01-15T14:00:00Z
resolved: false
severity: disrupted
affected:
  - API
section: issue
---

*Investigating* - Some API requests fail. We are looking into it. {{< track "2026-01-15 14:05:00" >}}
```

## Which reference to read

| Task | Read |
| --- | --- |
| Install, upgrade, update, Docker, hosting, private page | [references/install-and-deploy.md](references/install-and-deploy.md) |
| `config.yml` keys and values | [references/config.md](references/config.md) |
| Incidents, maintenance, records, metrics, admin panel | [references/content.md](references/content.md) |
| Skin, colours, logo, languages, custom HTML | [references/customisation.md](references/customisation.md) |
| JSON API, RSS, Atom, calendar, badges | [references/api-feeds-badges.md](references/api-feeds-badges.md) |
| Status on another website or app | the `cstate-embeds` skill |
| Write posts from a terminal or CI | the `cstate-cli` skill |
| Automatic checks that open incidents | the `cstate-monitorbot` skill |

Public docs: https://cstate.app/docs/usage/ , https://cstate.app/docs/customization/ , https://cstate.app/docs/api/ , https://github.com/cstate/cstate
