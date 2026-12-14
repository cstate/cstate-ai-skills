# Content

All content is Markdown with front matter. Write dates in UTC, for example `2026-01-15T14:00:00Z`. Files with `draft: true` are not published.

## Incidents

Folder `content/issues/`. Name files `YYYY-MM-DD-short-title.md`.

| Key | Value |
| --- | --- |
| `title`, `date` | Required. `date` is the start time. |
| `section` | `issue`. Required for status. |
| `resolved` | `false` while open, `true` when fixed. |
| `resolvedWhen` | End time. Without it, a resolved incident reads "resolved in under a minute". |
| `severity` | `notice`, `disrupted` or `down`. Other values do not change status. |
| `affected` | List of system names. |
| `informational` | `true` marks an announcement. v7 never counts it in the status. 6.0.2 does when `resolved: false` and `severity` are set, so omit `resolved`. |
| `pin` | `true` pins an informational post to the homepage. `false` keeps an open incident out of the homepage notices. |
| `recordKind` [v7] | `incident`, `announcement` or `maintenance`. |
| `scheduledStart`, `scheduledEnd` [v7 branch] | Planned times for calendar events. |

Body: newest update first, each with a label such as `*Investigating*`, `*Monitoring*`, `*Resolved*`. Add a time with `{{< track "2026-01-15 14:05:00" >}}`.

Resolve an incident:

```yaml
resolved: true
resolvedWhen: 2026-01-15T15:20:00Z
```

Add a `*Resolved*` update at the top of the body. Build and deploy.

The worst open severity wins: `down`, then `disrupted`, then `notice`.

## Planned maintenance

1. Announce. No `resolved` key, so the status stays the same:
   ```yaml
   ---
   title: Database maintenance on February 1
   date: 2026-02-01T22:00:00Z
   scheduledStart: 2026-02-01T22:00:00Z
   scheduledEnd: 2026-02-01T23:00:00Z
   section: issue
   recordKind: maintenance
   informational: true
   pin: true
   severity: notice
   affected:
     - API
   ---
   ```
2. At the start: remove `informational` and `pin`, add `resolved: false`. Build and deploy.
3. At the end: set `resolved: true` and `resolvedWhen`. Build and deploy.

`severity: notice` gives the post an "Add to calendar" button. 6.0.2 and v7-r1 ignore `scheduledStart` and `scheduledEnd`; put the start time in `date`.

Nothing changes on a timer. Each step needs a build, so tell the user who does it.

## System pages and other pages

- `content/affected/<slug>/_index.md` (`title` = system name, plus text) sets the page of one system. `<slug>` is the name in lower case with hyphens: `Media Proxy` is `media-proxy`.
- Ordinary pages go in `content/pages/`.

## Operational records [v7]

Records are posts that do not change service status, whatever their `severity`.

| Folder | `recordType` | Default `state` |
| --- | --- | --- |
| `experiments` | `experiment` | `active` |
| `release-notes` | `release-note` | `completed` |
| `changelog` | `changelog` | `completed` |
| `roadmap` | `roadmap` | `active` |
| `evals` | `eval-report` | `completed` |
| `agent-runs` | `agent-run` | `completed` |
| `decisions` | `decision` | `completed` |
| `research` | `research-note` | `completed` |

Put an `_index.md` with `title` and `description` in each folder. Add `content/records/_index.md` for a combined list at `/records/`.

```yaml
---
title: New search rollout
date: 2026-03-01T09:00:00Z
recordType: experiment
recordKind: experiment
state: active
severity: none
pin: false
affected:
  - API
summary: A new search index for 5 percent of requests.
---
```

- `state`: `active`, `completed` or `archived`. Experiments also accept `running`, `starting-soon` and `planned`. An experiment with a future date is "starting soon".
- `severity`: `none`, `notice`, `disrupted` or `down`. An experiment with `notice` marks its systems with a flask icon.
- `pin: true` shows the record as a homepage notice.

## Custom record types

`params.recordSections` **replaces** the default list. List every type that the site uses:

```yaml
params:
  recordSections:
    - section: release-notes
      recordType: release-note
      label: Release note
      pluralLabel: Release notes
    - section: security
      recordType: security-advisory
      label: Security advisory
      pluralLabel: Security advisories
```

A folder that is not in the list has ordinary pages.

## Metrics and upstream status [v7 branch]

Set `params.publicMetrics: true`, then add `data/metrics.json`. Only series with `public: true` are published.

```json
{"series": [{"id": "api-latency", "title": "API latency", "unit": "ms", "public": true,
  "staleAfterSeconds": 180,
  "points": [{"at": "2026-01-15T14:00:00Z", "value": 120}, {"at": "2026-01-15T14:01:00Z", "value": null}]}]}
```

- `id`: lower-case letters, digits and hyphens. `value: null` is a gap.
- CSV works too: `assets/metrics.csv` with the header `id,title,unit,public,at,value`.
- A static build shows the data it had at build time. Something must update the file and rebuild.

Set `params.upstreamComponents: true`, then add `data/upstreams.json`:

```json
{"components": [{"id": "cdn", "name": "CDN provider", "url": "https://status.example.net/",
  "public": true, "status": "ok", "observedAt": "2026-01-15T14:00:00Z", "maxAgeSeconds": 900}]}
```

`status` is `ok`, `notice`, `disrupted` or `down`. Old data shows as unknown. Upstream status never changes your own status.

## Ways to create files

- By hand, or in the Git web editor.
- `hugo new content issues/2026-01-15-api-errors.md` uses the theme template. Fill `title`, `date`, `severity` and `affected`, and set `resolved: false`. With these empty, the status does not change.
- The `cstate-cli` skill.
- [v7] A form on your site: add `{{< report repository="https://github.com/example/status" branch="main" >}}` to a page. `provider` is `github` (default) or `gitlab`. `labels` changes the form text. The form builds a Markdown file to download or open in the Git editor. Nothing publishes until someone commits it. v7-r1 makes incidents only; branch `v7` makes all record types.

## Admin panel

The theme ships it in `themes/cstate/exampleSite/static/admin/`. The example repository does not include it.

```bash
mkdir -p static && cp -R themes/cstate/exampleSite/static/admin static/
```

- Open `/admin/`. Both versions load Decap CMS.
- Set the backend in `static/admin/config.yml`. v7 ships `git-gateway`, which fits Netlify. 6.0.2 ships `github`. For other hosts, follow the CMS documentation.
- The page loads its scripts from unpkg.com.
- [v7] For custom record types, edit `record_sections` in `static/admin/config.yml` too.
- After you save site settings in the admin, review the `config.yml` diff.
