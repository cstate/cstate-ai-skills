# Feed contract

The embeds read the homepage feed, `/index.json`. Do not use `/issues/index.json` for them. Full field list: the `cstate-status-page` skill, or https://cstate.app/docs/api/ .

## Fields

| Field | Used for | From |
| --- | --- | --- |
| `summaryStatus` | `ok`, `notice`, `disrupted`, `down`. Required. | 6.0.2 |
| `baseURL` | Fallback link | 6.0.2 |
| `systems[].name`, `.status` | Status of selected systems | 6.0.2 |
| `systems[].unresolvedIssues[]` | Incident `title`, `severity`, `permalink`, `resolved`, `informational`, `createdAt`, `lastMod`, `contentRevision` | 6.0.2; `contentRevision` branch `v7` |
| `records[]` | `title`, `recordType`, `state`, `severity`, `pin`, `affected`, `createdAt`, `summary`, `permalink`, `label` | v7; `label` branch `v7` |
| `maintenance` | `schemaVersion: 1`, `events[]` with `title`, `start`, `end`, `affected`, `permalink` | branch `v7` |
| `upstreams` | `schemaVersion: 1`, `components[]` with `id`, `name`, `status`, `observedAt`, `maxAgeSeconds`, `url` | branch `v7` |
| `metrics` | `schemaVersion: 1`, `series[]` with `id`, `title`, `unit`, `public`, `points[]`, `staleAfterSeconds` | branch `v7` |

## Your own code

```js
let status = 'unknown';
try {
  const response = await fetch('https://status.example.com/index.json', { cache: 'no-store' });
  if (response.ok) {
    const data = await response.json();
    if (['ok', 'notice', 'disrupted', 'down'].includes(data.summaryStatus)) status = data.summaryStatus;
  }
} catch {}
```

- Render titles and summaries as text, not as HTML.
- Accept only `http:` and `https:` links from the feed.

## Reuse the widget's selection logic

`status-contract.mjs` has pure functions with no DOM. They work in Node and in the browser.

```js
import { selectStatus, selectMetrics } from './status-contract.mjs';

const selected = selectStatus(data, { components: ['API'], showMaintenance: true });
// null when data is not a cState homepage feed
// else {status, title, label, href, ...}
```

Options: `showRecords`, `recordTypes`, `components`, `showMaintenance`, `showUpstreams`, `metricIds` (array; empty means all public), `now`.

Rules that it applies:

- With `components`, the status is the worst of those systems. If no name matches, it is `unknown`. Wrong names beside right ones are ignored.
- When the status is not `ok`, the headline is the worst open incident, then the newest.
- Stale metric values and stale upstream data read as unknown.
