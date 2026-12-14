---
name: cstate-embeds
description: Show the status of a cState status page on another website or app. Covers the cstate-widget floating card, compact pill and footer badge with all attributes and events, the status dot, the alert dialog, SVG badges, reading the cState index.json feed from your own code, CORS, and the read-only support panels for Crisp, Intercom, Chatwoot and Zendesk (not public yet). Use when the user wants a cState status badge, dot, banner or widget in a site, footer, README, docs, app or helpdesk. Not for building the status page itself (use cstate-status-page) or for widgets of other status products.
---

# cState embeds

Every embed reads the public output of a cState status page. No API key and no backend.

## Pick one

| Need | Use | JavaScript | Reference |
| --- | --- | --- | --- |
| Image in a README, docs or email | SVG badge | none | below |
| Dot beside a footer link | `dot-indicator.js` | classic script | [scripts](references/scripts.md) |
| Pop-up during a disruption or outage | `dialog.js` | classic script | [scripts](references/scripts.md) |
| Floating card, compact pill or footer badge | `cstate-widget` | ES module | [widget](references/widget.md) |
| Own UI or server code | fetch `/index.json` | any | [feed contract](references/feed-contract.md) |

Source: https://github.com/cstate/html-embed . Use branch `v7`. The default branch `main` has only older scripts and no widget.

## Check before you embed

1. Get the status page address from the user. Examples here use `https://status.example.com`.
2. Check the feed:
   ```bash
   curl -sI https://status.example.com/index.json | grep -i -E '^HTTP|access-control-allow-origin'
   ```
3. The status must be 200. For JavaScript on another origin, `Access-Control-Allow-Origin` must be `*` or the site's origin. If it is missing, add it on the status page host.
4. The feed must be public. The widget sends no cookies, so a page behind a sign-in cannot feed it.

## Quick start: widget

```bash
git clone -b v7 https://github.com/cstate/html-embed.git
cp html-embed/cstate-widget.mjs html-embed/status-contract.mjs <site-public-folder>/
```

```html
<script type="module" src="/cstate-widget.mjs"></script>
<cstate-widget src="https://status.example.com/" position="bottom-right"></cstate-widget>
```

## SVG badges

No JavaScript and no CORS. The status page makes them at build time.

```html
<a href="https://status.example.com/"><img src="https://status.example.com/index.svg" alt="Service status"></a>
<img src="https://status.example.com/affected/api/index.svg" alt="API status">
```

The system badge path uses the system name in lower case with hyphens. It exists only after that system has an incident, or with `content/affected/<slug>/_index.md` on the status page.

For updates by subscription, link `/index.xml` (RSS). v7 also has `/index.atom` and, on branch `v7`, `/maintenance.ics`.

## Rules that agents get wrong

1. Copy both widget files into the same folder of the user's site. Do not load them from GitHub.
2. The widget is hidden while all is well, the badge variant too. Add `show-healthy` to test it, and for a permanent footer badge.
3. `components` takes exact system names. If no name matches, the widget shows "Status unknown". A wrong name beside a right one is ignored without a warning.
4. `record-types` needs `show-records`.
5. The dot and dialog scripts check once, at page load. Change the demo address in the file before use.
6. The status changes only when the status page is built again.
7. Widget and dialog text is English. The widget has no translation option.
8. The widget labels every `notice` status "Maintenance in progress", also when the incident is not maintenance.
9. Embeds do not read the status page colours. Change widget surface colours with CSS variables; see [widget](references/widget.md#styling).
10. Never put a write token or any secret in an embed.
11. A failed request means unknown, never operational.

## Support panels (not publicly available yet)

Read-only cState status panels for helpdesks (Crisp, Intercom, Chatwoot, Zendesk) are not publicly available yet. Do not give install steps, a repository link or settings. Today, put the widget on the customer-facing site.
