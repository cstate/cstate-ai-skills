# Install, update and deploy

Needs Git and Hugo: 0.80.0 or later for 6.0.2, 0.158.0 or later for v7. Check with `hugo version`.

## Example repository (6.0.2)

```bash
git clone --recursive https://github.com/cstate/example.git status
cd status
hugo serve
```

- `--recursive` downloads the theme into `themes/cstate`. Without it, the folder is empty.
- To start the user's own repository on GitHub: https://github.com/cstate/example/generate
- One-click Netlify: https://app.netlify.com/start/deploy?repository=https://github.com/cstate/example
- The example repository has no admin panel. See [content](content.md#admin-panel).

## Theme as a git submodule

```bash
mkdir status && cd status && git init
git submodule add -b v7 https://github.com/cstate/cstate themes/cstate   # stable: -b master
git -C themes/cstate checkout v7-r1 && git add themes/cstate   # only to pin v7-r1
cp themes/cstate/exampleSite/config.yml themes/cstate/exampleSite/netlify.toml themes/cstate/exampleSite/vercel.json .
cp -R themes/cstate/exampleSite/content themes/cstate/exampleSite/layouts themes/cstate/exampleSite/static .
hugo serve
```

Pin the version before you copy, so the config and content match the theme.

The copy includes the admin panel in `static/admin`. Keep it only if the user wants `/admin/` published.

Then set `title`, `baseURL`, `description`, `categories`, `systems`, `useLogo`, `logo` and `footerLinks`, and remove the demo content. The shipped values are demo branding.

## Upgrade an example-repository site from 6.0.2 to v7

Commit the current state first.

1. Switch the theme:
   ```bash
   git -C themes/cstate fetch origin --tags
   git -C themes/cstate checkout v7-r1     # or: origin/v7
   ```
2. In `config.yml`, copy `outputs`, `mediaTypes` and `outputFormats` from `themes/cstate/exampleSite/config.yml`. v7 adds Atom. Branch `v7` also adds the calendar.
3. Keep `dateFormat` and `incidentPostsPerPage` set.
4. Set `HUGO_VERSION` to 0.158.0 or later in `netlify.toml` or in the host settings. The example repository sets 0.80.0.
5. The default look changes to the `modern` skin. For the original look, set `params.skin: classic`.
6. `informational: true` incidents no longer change the status.
7. Run `hugo` and check the result.

## Update the theme

- Stable: `git submodule foreach git pull origin master`
- v7 branch: `git -C themes/cstate fetch origin && git -C themes/cstate checkout origin/v7`
- v7-r1 is a fixed tag. Stay on it or move to the branch.
- Never run the `master` command on a v7 site. It merges the stable branch into v7.

After an update, build, then commit the submodule pointer with `git add themes/cstate`.

## Docker

Build from the theme repository:

```bash
git clone -b v7 https://github.com/cstate/cstate.git && cd cstate
docker build -t cstate:local .
docker run -d --name cstate -p 8080:80 -v cstate-site:/app \
  -e CSTATE_BASE_URL=http://localhost:8080/ cstate:local
```

[v7] behaviour:

- An empty `/app` gets the example site. Mount your own site there.
- The theme comes from the image, not from your `themes/` folder.
- The site builds when the container starts. Restart it after a change.
- A failed build stops the web server from starting. Read `docker logs cstate`.
- `CSTATE_BASE_URL` sets `baseURL`. `CSTATE_SITE_DIR` changes the site folder from `/app`.
- The image serves plain HTTP and adds no CORS header. Put a reverse proxy in front for TLS and CORS.

v7-r1 image archives are on https://github.com/cstate/cstate/releases/tag/v7-r1 . The registry image is not public. Download the archive and `SHA256SUMS` (ask the user before you download), then:

```bash
sha256sum -c --ignore-missing SHA256SUMS      # macOS: shasum -a 256 -c --ignore-missing SHA256SUMS
docker load -i cstate-linux-amd64.tar.gz
docker run -d --name cstate -p 8080:80 -v cstate-site:/app \
  -e CSTATE_BASE_URL=http://localhost:8080/ cstate:verify-amd64
```

Use `arm64` in both names on ARM hosts.

On `master`, the `Dockerfile` builds a 6.0.2 image. Mount a volume at `/app`.

## Static hosts

Settings for a Git-connected host: build command `hugo`, publish folder `public`, variable `HUGO_VERSION` (0.158.0 or later for v7).

| Host | Notes |
| --- | --- |
| Cloudflare Pages | Use the settings above. |
| Netlify | `netlify.toml` in the example sets the build and CORS headers. Check `HUGO_VERSION`. |
| Vercel, render.com | Use the settings above. `vercel.json` in the example sets CORS headers. |
| GitLab Pages | The example `.gitlab-ci.yml` pins Hugo 0.100.2 and builds `master` only. For v7, change the image to Hugo 0.158.0 or later, and check the branch name. |
| GitHub Pages | cState ships no workflow. Use a Hugo workflow that checks out submodules. |
| Own server | Run `hugo`, then copy `public/`. Serve `.mjs` files with a JavaScript MIME type. |

Set `baseURL` to the real address before the build. A `baseURL` of `/` is not supported.

For embeds on another domain, the host must send `Access-Control-Allow-Origin`. `static/_headers` in the example does this on hosts that read `_headers` files.

## Private page

cState has no login and no private mode. Hosted private pages are not available yet.

- Put access control of the host in front: single sign-on proxy (for example Cloudflare Access), host password protection, HTTP basic auth or VPN.
- Protect every path, not only the HTML: `index.json`, the other `.json` files, feeds, `.ics`, `.svg` badges and `/admin/`.
- Keep the Git repository private.
- Browser embeds on other sites cannot read a protected feed.
- Test in a signed-out browser: open `/` and `/index.json`. Both must be refused.
