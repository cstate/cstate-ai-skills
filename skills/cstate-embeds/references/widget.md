# cstate-widget

A custom element in branch `v7` of https://github.com/cstate/html-embed (development source, not a published package). Host `cstate-widget.mjs` and `status-contract.mjs` side by side. The server must serve `.mjs` as JavaScript.

```html
<script type="module" src="/cstate-widget.mjs"></script>
<cstate-widget src="https://status.example.com/" variant="card" theme="system" position="bottom-left"></cstate-widget>
```

## Attributes

| Attribute | Values | Default |
| --- | --- | --- |
| `src` | Status page root, or the full URL of its root `index.json` | none |
| `variant` | `card`, `compact` (small floating pill), `badge` (inline, for footers) | `card` |
| `theme` | `light`, `dark`, `system` | follows the system |
| `position` | `top-left`, `top-center`, `top-right`, `bottom-left`, `bottom-center`, `bottom-right` | `bottom-left` |
| `show-healthy` | present: stay visible while operational | off |
| `poll` | Seconds between checks, at least 10 | `60` |
| `components` | Comma-separated system names. The status is the worst of these. | all |
| `show-records` | present: active v7 records that are pinned, or have `notice`, `disrupted` or `down` | off |
| `record-types` | Comma-separated, for example `release-note,experiment`. Needs `show-records`. Shows every record of these types, also completed and unpinned ones. | all |
| `show-maintenance` | present: planned and running maintenance | off |
| `show-upstreams` | present: provider status | off |
| `metrics` | Comma-separated metric IDs. Empty value means all public series. | off |

`position` has no effect on `badge`. On screens up to 480 px wide, the card spans the width. `src` is required, unless you set `element.data` to a feed object.

Records need a v7 status page. Maintenance, upstreams and metrics need a page from cState branch `v7`.

## Behaviour

- The card shows the incident title, a status label and a "View updates" link. The pill and badge show only the label, as a link. Links open in a new tab.
- Records, maintenance and upstream issues lead the card only while the status is `ok`.
- On an operational page, only a selected record, running maintenance or an upstream issue makes the widget appear. Scheduled maintenance and metrics need `show-healthy`. A completed record of a listed type keeps the widget visible.
- The card also lists up to 1 maintenance event, 2 upstreams and 2 metric charts, when selected.
- Visitors can close the card and pill. The choice lasts while the browser tab is open. A new or changed incident shows again. The badge cannot be closed.
- Checks pause while the tab is hidden. A request times out after 10 seconds.
- If the feed fails or is not a cState homepage feed, the widget says that status is unavailable, with the last known status if it has one. It does not hide.
- The widget sends requests without credentials and needs no token.

## Events

Listen on the element.

| Event | `detail` |
| --- | --- |
| `cstate:load` | none; a feed request succeeded |
| `cstate:status` | `{data, selected}`; also bubbles |
| `cstate:error` | `{message}` |
| `cstate:dismiss` | none |

```js
document.querySelector('cstate-widget')
  .addEventListener('cstate:status', (event) => console.log(event.detail.selected.status));
```

## Styling

The widget uses Shadow DOM.

```css
cstate-widget::part(surface) { border-radius: 8px; }
cstate-widget { --widget-bg: #101418; --widget-ink: #f5f7fa; --widget-muted: #aab4c0; }
```

The accent dot colour follows the status and is set by the widget.

## In a bundled app

```js
import './cstate-widget.mjs';
```

Import it in the browser only. It uses `HTMLElement`, so server rendering fails on import.

With a strict Content-Security-Policy, allow the status page in `connect-src`, and allow the widget's inline style.

## Configurator

`widget.html` in the repository previews the options and writes the snippet. It needs `widget-demo.mjs` and both modules beside it, served over HTTP.
