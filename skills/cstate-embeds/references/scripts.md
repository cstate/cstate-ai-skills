# Dot, dialog and basic scripts

Plain classic scripts from https://github.com/cstate/html-embed , branch `v7`. Copy the file into the user's site and edit the variables at the top. Each file ships with a demo address; replace it. Each runs once when the page loads.

## Status dot: dot-indicator.js

In the file:

```js
var cStateAPIRoot = 'https://status.example.com/index.json'
var cStateDotTargetElement = document.querySelector('.status-indicator');
```

In the page, with the script after the element:

```html
<a href="https://status.example.com/">Status <span class="status-indicator"></span></a>
<script src="/dot-indicator.js"></script>
```

| Status | Colour |
| --- | --- |
| `ok` | `#4caf50` |
| `notice` | `#607d8b` |
| `disrupted` | `#ff9800` |
| `down` | `#82071e` |
| other | `#333` |

The script sets an `aria-label` on the dot. If the request fails, the dot stays empty. It uses the first `.status-indicator` only.

## Alert dialog: dialog.js

In the file, without a slash at the end:

```js
var cStateRoot = 'https://status.example.com'
```

```html
<script src="/dialog.js"></script>   <!-- before </body> -->
```

- Shows a box at the bottom left when the status is `disrupted` or `down`. Visitors can close it. It returns on the next page load.
- `notice` and `ok` show nothing by default.
- To show active v7 records on a healthy page too, pinned or not (roadmap items are active by default), set this before the script:
  ```html
  <script>var cStateShowRecordNotices = true;</script>
  ```
- The titles and text are in the file in English. Edit them for another language.
- The box is white, also in dark mode. Edit the CSS in the file to change it.
- `cStateAlertFunc()` checks again, and adds another box each time. Remove `#cStateAlertDiv` first.
- It adds inline style and an inline click handler, which a strict Content-Security-Policy blocks.

## No UI: basic-v1.js

Set `cStateAPIRoot` to the full `index.json` URL. The script reads `summaryStatus` into `cStateAPIStatus` and does nothing else. Add your own code after the line that sets it.

## Older copies

The scripts on branch `main` differ. Its dialog also opens for `notice`, and logs a `TypeError` on the last line. Take the files from `v7`.
