# JSON API, feeds, calendar and badges

All are static files from the last build. All are read-only and public. There is no key.

## JSON API paths

| Path | Content |
| --- | --- |
| `/index.json` | Summary, categories, systems, pinned notices, settings |
| `/issues/index.json` | All incidents, without bodies |
| `/issues/<file-slug>/index.json` | One incident with `body` (HTML) |
| `/affected/<system-slug>/index.json` | One system and its posts |
| `/pages/<slug>/index.json` | One ordinary page |
| `/records/index.json` [v7] | All records. Needs `content/records/_index.md` |
| `/<section>/index.json`, `/<section>/<slug>/index.json` [v7] | One record type, one record |

`apiVersion` is `2.0` on 6.0.2 and `2.1` on v7.

## /index.json

| Key | Content |
| --- | --- |
| `is`, `cStateVersion`, `apiVersion` | `is` is `"index"`. |
| `summaryStatus` | `ok`, `notice`, `disrupted` or `down`. |
| `title`, `description`, `baseURL`, `languageCode`, `languageCodeHTML` | Site data. |
| `categories[]` | `name`, `description`, `hideTitle`, `closedByDefault`. |
| `systems[]` | `name`, `description`, `category`, `status`, `unresolvedIssues[]`. |
| `pinnedIssues[]` | Only informational posts with `pin: true`. Not the open incidents. |
| `tabs[]` | Only when `customTabs` is set. |
| `buildDate`, `buildTime`, `buildTimezone` | Time of the last build. |
| `colorBrand`, `colorOk`, `colorDisrupted`, `colorDown`, `colorNotice`, `alwaysKeepBrandColor`, `logo`, `googleAnalytics` | Settings. |

v7 adds `records[]`, plus `activeRecords[]` on systems, and experiment fields on systems and categories. Branch `v7` adds `metrics`, `upstreams` and `maintenance`, each with `schemaVersion: 1`. The API uses system `name`, not `displayName`.

Incident object: `is`, `title`, `createdAt`, `lastMod`, `permalink`, `severity`, `resolved`, `informational`, `resolvedAt` (empty while open), `affected`, `filename`.

| Where | Added fields |
| --- | --- |
| `/index.json` and `/issues/index.json` [v7] | `kind`, `statusImpact`, `pin` |
| `/index.json` [v7 branch] | `contentRevision` |
| `/issues/<file-slug>/index.json` | `body` |
| `/issues/<file-slug>/index.json` [v7 branch] | `kind`, `scheduledStart`, `scheduledEnd`, `contentRevision` |

Record object [v7]: `is`, `recordType`, `kind`, `title`, `createdAt`, `lastMod`, `permalink`, `state`, `severity`, `statusImpact`, `pin`, `affected`, `filename`, `summary`. Branch `v7` adds `label` and `contentRevision`.

v7 times are RFC 3339. On 6.0.2, `createdAt` and `lastMod` look like `2026-01-15 14:00:00 +0000 UTC`, and `resolvedAt` is RFC 3339.

```bash
curl -s https://status.example.com/index.json | jq '.summaryStatus'
curl -s https://status.example.com/issues/index.json \
  | jq '[.pages[] | select(.resolved == false and .informational != true) | {title, severity, permalink}]'
```

Treat a failed request as unknown, never as `ok`.

## RSS and Atom

| Path | Content |
| --- | --- |
| `/index.xml`, `/index.atom` [v7] | Main feed |
| `/issues/index.xml` | Incidents |
| `/affected/<system-slug>/index.xml` | One system |
| `/records/index.xml`, `/<section>/index.xml` [v7] | Records |

v7 also writes `index.atom` beside each section feed. `disableIncidentHistory: true` empties the main feeds.

## Calendar [v7 branch]

`/maintenance.ics` lists posts with `recordKind: maintenance`. Start is `scheduledStart`, else `date`. End is `scheduledEnd`, else `resolvedWhen`, else one hour after the start. It needs the `calendar` output and output format in [config](config.md#minimal-working-file).

In all versions, a `severity: notice` incident page has an "Add to calendar" button.

## Badges

SVG images of the current status:

```markdown
![Status](https://status.example.com/index.svg)
![API status](https://status.example.com/affected/api/index.svg)
```

- A system badge exists only if the system has an incident or `content/affected/<slug>/_index.md`.
- Badge colours come from `ok`, `disrupted`, `down` and `notice`. Set all four.
- Images need no CORS and no JavaScript. Image caches can delay updates.

## CORS

JavaScript on another origin needs `Access-Control-Allow-Origin` on the JSON files. See [install and deploy](install-and-deploy.md#static-hosts).
