# Authoring with the CLI

## Contents

- [Non-interactive: `create --input`](#non-interactive-create---input)
- [`validate`](#validate)
- [Interactive: `create` and `draft`](#interactive-create-and-draft)
- [Resolve or update a post](#resolve-or-update-a-post)
- [Hugo: `dev`, `serve`, `build`](#hugo-dev-serve-build)
- [Audience builds](#audience-builds)
- [CI and scheduled jobs](#ci-and-scheduled-jobs)

## Non-interactive: `create --input`

```sh
cstate create --input incident.json --site /srv/status-site --json
cstate create --input - --site . --json < record.json
```

With `--json`, success prints `{"path": "...", "recordType": "..."}`. A nonzero exit means nothing was written.

```json
{
  "recordType": "incident",
  "title": "API latency",
  "date": "2026-10-25T12:00:00Z",
  "severity": "disrupted",
  "affected": ["API"],
  "body": "*Investigating* - We see elevated response times."
}
```

Allowed fields. Any other field is an error.

| Field | Type | Applies to | Notes |
| --- | --- | --- | --- |
| `recordType` | string | all | `incident` (default), `experiment`, `release-note`, `changelog`, `roadmap`, `eval-report`, `agent-run`, `decision`, `research-note` |
| `title` | string | all | Required |
| `date` | string | all | ISO timestamp with `Z` or an offset, or `YYYY-MM-DD HH:mm:ss` in the machine's time zone. Default: now. An incident cannot start in the future. |
| `body` | string | all | Markdown |
| `affected` | string[] | all | Each name must match `params.systems[].name` in `config.yml`. Matching is exact. |
| `severity` | string | all | Incident: `notice` (default), `disrupted`, `down`. Other records: `none`, `notice`. |
| `resolved` | boolean | incident | Default `false` |
| `resolvedWhen` | string | incident | Needs `resolved: true`. Not before `date`, not in the future. A resolved incident needs it. |
| `informational` | boolean | incident | A notice that is not downtime, for example planned maintenance. No resolution fields. |
| `state` | string | non-incident | `active`, `completed`, `archived` |
| `pin` | boolean | all | Pin to the homepage announcement band |
| `summary` | string | all | Short text for status surfaces |
| `automated` | boolean | all | Marks a machine-written post |

Where files go: incidents to `content/issues/`, records to `content/experiments`, `content/release-notes`, `content/changelog`, `content/roadmap`, `content/evals`, `content/agent-runs`, `content/decisions`, `content/research`. The file name is `YYYY_MM_DD_<title-slug>.md` with the UTC date.

Records other than incidents need the v7 theme to show on the site.

## `validate`

```sh
cstate validate --input draft.json --site /srv/status-site
```

Same checks as `create`. Prints JSON with `path`, `recordType`, `valid: true` and `markdown`. Writes nothing.

## Interactive: `create` and `draft`

Both need a terminal (SSH is fine).

- `cstate create` asks what to make (incident or informational post, or a v7 record), then title, times, severity and affected systems.
- `cstate draft` starts from a template: Incident Post, Maintenance, Postmortem, Experiment, Release Note, Changelog Entry, Roadmap Update, Eval Report, Agent Run, Decision Record, Research Note. It uses the current folder; there is no `--site`.

The Maintenance template asks for a start and end time and creates an informational post.

## Resolve or update a post

The CLI has no resolve command. Edit the Markdown file:

```yaml
resolved: true
resolvedWhen: 2026-10-25T13:10:00Z
```

Add a line to the body for each update, newest first, for example `*Resolved* - Latency is normal again. {{< track "2026-10-25T13:10:00Z" >}}`.

## Hugo: `dev`, `serve`, `build`

The three commands pass every extra argument to Hugo, in order.

```sh
cstate serve                                   # hugo server
cstate serve -- --bind 127.0.0.1 --port 1313
cstate build --baseURL https://status.example.com/ --destination public
cstate build -w
```

A leading `--` belongs to the CLI and is removed. Hugo's exit code is passed through, so CI fails when the build fails.

## Audience builds

One source site, one static tree per audience (for example public and staff).

```yaml
# audiences.yml, kept outside content/ and data/
audiences:
  public:
    baseURL: https://status.example.com/
  staff:
    baseURL: https://staff.example.com/
    title: Example staff status
assets:
  - path: static/staff-handbook.pdf
    audiences: [staff]
```

```sh
cstate audiences --site . --config audiences.yml --output /tmp/audience-builds --theme-root /path/to/cstate
```

- Mark posts, systems in `config.yml` and data entries with `audiences: [staff]`. No `audiences` key means everyone. An empty list means nobody.
- `assets/metrics.csv` uses an `audiences` column with names separated by `|`.
- A post that affects a system hidden from an audience is removed for that audience.
- Audience names are lowercase slugs. Only `baseURL` and `title` can differ per audience.
- The output folder must be empty and outside the site. The site needs one YAML or JSON config file (no `config/` folder), YAML front matter and no symlinks.
- Everything without an `audiences` mark is shared, including other assets and free text. Nothing is redacted.
- **Filtering is not access control.** Put a sign-in in front of the private tree at the host.

## CI and scheduled jobs

```sh
cstate create --input /path/incident.json --site /srv/status-site --json
cstate build --source /srv/status-site
```

The CLI runs once and exits. Commit and push stay explicit steps. For checks that run all the time and open incidents by themselves, use cState Monitor.
