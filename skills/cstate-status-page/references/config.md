# config.yml

Start from `themes/cstate/exampleSite/config.yml`. It has a comment for each key. Indent with spaces. Quote colour values. Keys are case-sensitive.

## Minimal working file

It builds on 6.0.2, v7-r1 and branch `v7`. The `atom` entries are for v7 and `calendar` is for branch `v7`. Older themes warn about a missing layout for them and still build.

```yaml
title: Example Status
baseURL: https://status.example.com/
locale: en
defaultContentLanguage: en
buildFuture: true
enableGitInfo: false
theme: cstate
preserveTaxonomyNames: true
taxonomies:
  affected: affected
outputs:
  page: [html, json]
  section: [html, json, rss, atom]
  home: [calendar, html, json, rss, atom, svg]
  term: [html, json, rss, atom, svg]
mediaTypes:
  application/atom+xml:
    suffixes: [atom]
outputFormats:
  calendar:
    baseName: maintenance
    protocol: https://
    mediaType: text/calendar
    isPlainText: true
  atom:
    mediaType: application/atom+xml
    noUgly: true
  svg:
    isPlainText: true
    mediaType: image/svg+xml
params:
  categories:
    - name: Services
  systems:
    - name: API
      category: Services
    - name: Website
      category: Services
      link: https://example.com/
  enableUptimeHistogram: true
  enableCustomHTML: false
  dateFormat: January 2, 2006 at 3:04 PM
  shortDateFormat: "15:04 — Jan 2"
  incidentPostsPerPage: 10
  useRelativeTime: true
  description: We post updates here when something is wrong.
  brand: "#0500FF"
  ok: "#008000"
  disrupted: "#cc4400"
  down: "#e60000"
  notice: "#24478f"
  alwaysKeepBrandColor: true
  googleAnalytics: UA-00000000-1
```

## Top level

| Key | Value |
| --- | --- |
| `title` | Name of the status page. |
| `baseURL` | Full public address. A path is allowed, for example `https://example.com/status/`. |
| `locale` | Language tag for `<html lang>`. On Hugo older than 0.158.0 (6.0.2 only), use `languageCode`. |
| `defaultContentLanguage` | Translation file, for example `en`, `de`, `lt`. |
| `buildFuture` | Keep `true`, so posts with a future date are built. |
| `enableGitInfo` | Git dates for "last updated". Needs a Git checkout. |
| `theme`, `preserveTaxonomyNames`, `taxonomies`, `outputs`, `mediaTypes`, `outputFormats` | Required by the theme. Keep the shipped values. |

## Categories and systems

| `params.categories[]` | Meaning |
| --- | --- |
| `name` | Required. The page shows categories in this order. |
| `description` | Text under the name. |
| `closed: true` | Collapsed on first load. |
| `untitled: true` | Hides the category name. |

| `params.systems[]` | Meaning |
| --- | --- |
| `name` | Required. The ID that `affected` uses. |
| `category` | Required. Must equal a category `name`. |
| `description` | Markdown text. |
| `link` | External link beside the name. |
| `displayName` | Shown label. `affected` still uses `name`. |
| `histogram: false` | No uptime histogram for this system. |
| `partial` | Partial in `layouts/partials/` to show under the system. It receives `system` and `incidents`. |

## Display

| Key under `params` | Value |
| --- | --- |
| `enableUptimeHistogram` | `true` shows a daily uptime histogram per system. |
| `hideComponentUptimePercent` [v7] | `true` hides the percentage. |
| `dateFormat`, `shortDateFormat` | Go date layouts, built from `January 2, 2006 15:04`. |
| `useRelativeTime` | `true` shows "x min ago". Write content dates in UTC. |
| `skipSeconds` | `true` hides seconds in relative times. |
| `enableLastMod` | "Last updated" under posts. |
| `disableIncidentHistory` | `true` hides history and empties the main RSS and Atom feeds. |
| `incidentHistoryFormat` | `yearly` (default) or `monthly`, on `/issues/`. |
| `incidentPostsPerPage` | Number of posts on the homepage. |
| `incidentMaxAgeYears` | Hides older posts from the `/issues/` archive only. |
| `homepageHistoryMode` [v7] | `combined` (default) or `separate` for records. |
| `disableComplexCalculations` | `true` skips downtime averages on system pages. |

## Look, links and code

| Key under `params` | Value |
| --- | --- |
| `skin` [v7] | `modern` (default) or `classic`. |
| `disableDarkMode` | `true` turns off automatic dark mode. |
| `useLogo`, `logo` | `true` and a path in `static/` (for example `logo.png`) or a full URL. |
| `description` | Text in the footer and meta tags. |
| `useLargeHeaderDesign` | `true` uses the large header markup. |
| `headerTextColor` | `white` or `black`. Classic skin only. |
| `brand`, `ok`, `disrupted`, `down`, `notice` | Hex colours. Set all of them; badges use them. |
| `alwaysKeepBrandColor` | `false` lets the classic header take the status colour. |
| `customTabs` | List of `name` and `link`, tabs on the homepage. |
| `footerLinks` [v7] | List of `name` and `link`. |
| `footer` [v7 branch] | `compact` or `wide`, modern skin. |
| `enableCustomHTML` | `true` loads `layouts/partials/custom/`. |
| `googleAnalytics` | `UA-00000000-1` keeps analytics off. Keep the line: on 6.0.2 and v7-r1, removing it loads the Google tag script. |

## Optional data features

| Key under `params` | Value |
| --- | --- |
| `recordSections` [v7] | Replaces the default record types. See [content](content.md#custom-record-types). |
| `publicMetrics` [v7 branch] | `true` publishes series from data files. |
| `upstreamComponents` [v7 branch] | `true` shows provider status from `data/upstreams.json`. |
| `monitorBotComponents` [v7 branch] | `true` adds systems from `data/monitorbot/components.json`. Systems in config win. |
| `subscriptions` [v7 branch] | `links` (list of `label`, `url`) and `backend` (URL of a running subscription service). Leave unset for a static page. |
