# Customisation

Do not edit files in `themes/cstate`. Put overrides in the site folder, so theme updates stay clean.

## Skin and colours

[v7] `params.skin` is `modern` (default) or `classic`.

- Classic, and both skins on v7-r1, use `brand`, `ok`, `disrupted`, `down` and `notice` from config.
- [v7 branch] Modern uses its own CSS variables for the header, status banner and dots. Override them in `layouts/partials/custom/meta.html`, with `enableCustomHTML: true`:

```html
<style>
  body.skin-modern {
    --brand: #6d28d9;      /* focus and accents */
    --ok: #15803d;         /* operational system dot */
    --ok-on-ink: #3ecf7a;  /* mark in the "operational" banner */
    --warn: #f2b233;       /* disrupted */
    --down: #c62828;
    --info: #1d4ed8;       /* notice system dot */
  }
</style>
```

Other variables: `--ink`, `--paper`, `--surface`, `--line`, `--muted`, `--block` (banner background), `--cstate-font`. The override also applies in dark mode, so check both.

Badges use the config colours in both skins.

## Logo, favicon, dark mode

- Logo: put `static/logo.png`, then set `useLogo: true` and `logo: logo.png` (no leading slash).
- Favicon: put your own `favicon.ico` in `static/`. The theme adds no icon link. For other icon files, add `<link rel="icon" href="...">` in `custom/meta.html`.
- Dark mode follows the visitor's system. `disableDarkMode: true` turns it off.

## Custom HTML, CSS and JavaScript

Set `params.enableCustomHTML: true`. Create the files that you need in `layouts/partials/custom/`:

| File | Position |
| --- | --- |
| `meta.html` | In `<head>`, after the theme CSS |
| `above-header.html`, `below-header.html` | Around the header |
| `homepage-summary.html` | End of the homepage main area |
| `above-footer.html`, `below-footer.html` | Around the footer |

This code runs for every visitor. Add only scripts that the user asked for.

## Tabs and footer links

```yaml
params:
  customTabs:
    - name: Documentation
      link: https://example.com/docs
  footerLinks:        # [v7]
    - name: Support
      link: https://example.com/support
```

## Languages

Translation files: `bn`, `de`, `en`, `es`, `fr`, `id`, `it`, `ja`, `lt`, `mk`, `nl`, `pl`, `pt`, `ro`, `ru`, `se`, `tl`, `tr`, `uk`.

```yaml
locale: de
defaultContentLanguage: de
```

- If a translation file matches `locale`, it is used. So `locale: en` with `defaultContentLanguage: de` shows English.
- The Swedish file is `se`. Use `locale: sv` with `defaultContentLanguage: se`.
- A page has one language. The theme has no language switcher.
- Your incident text is not translated.

### Add or change strings

Missing strings show as empty text.

- 6.0.2: the translations are nearly complete.
- v7-r1: only `en` and `lt` are complete.
- Branch `v7`: only `en` is complete.

List the missing IDs:

```bash
comm -23 <(grep '^- id:' themes/cstate/i18n/en.yaml | sort) <(grep '^- id:' themes/cstate/i18n/de.yaml | sort)
```

Create `i18n/de.yaml` in the site folder with only the strings that you add or change:

```yaml
- id: recordType_incident
  translation: Störung
- id: history
  translation: Verlauf
```

Copy the structure of each entry from the theme's `en.yaml`, and translate all missing IDs. Then build and read the page.

For a new language, create `i18n/<code>.yaml` with all IDs from `en.yaml`.
