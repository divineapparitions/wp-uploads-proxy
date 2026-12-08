# Releasing

Maintainer reference for how Divine Apparitions Uploads Proxy is built and published. This file is
**not shipped** in the plugin zip — `docs/` is excluded by `.distignore` and by
`export-ignore` in `.gitattributes`.

## Distribution model: plain zip, no build step

The plugin runs from a plain zip with **no build step**. It has no runtime
Composer dependencies and loads its own classes through a self-contained PSR-4
autoloader (`autoload.php`), so `vendor/` is **development tooling only** and is
never shipped. Composer manages the dev tools (PHPUnit, PHPStan, PHP_CodeSniffer);
`composer.lock` is committed for reproducible CI but excluded from the package.

This means a raw source zip already works — there is no `composer install` step
for end users, and `composer`/`git archive` produces an installable plugin.

## What ships vs. what doesn't

- **Ships:** `divine-apparitions-uploads-proxy.php`, `autoload.php`, `src/`, `uninstall.php`,
  `readme.txt`, `LICENSE`, and any `languages/` translations.
- **Excluded from the package:** everything listed in `.distignore` (the
  WordPress.org build) and in the `export-ignore` block of `.gitattributes`
  (`git`/`composer archive`) — `tests/`, `docs/`, `vendor/`, `node_modules/`,
  `.wordpress-org/` (`.org` page assets, deployed separately to SVN `assets/`),
  CI config, and dev tooling config.
- Keep `.distignore` and the `.gitattributes` `export-ignore` list roughly in
  sync — they are two mechanisms expressing the same "dev-only, do not ship" set.

## Building the upload package

> **Always upload the zip produced by `bin/build-zip.sh`.** Do **not** right-click
> the plugin folder and "Compress" in Finder/Explorer (that injects `__MACOSX/` and
> `.DS_Store` entries that break WordPress.org's readme/header detection — symptom:
> the review reports "We cannot find the readme.txt" and "We cannot find the file
> containing plugin headers" even though both exist), and do **not** upload GitHub's
> "Download ZIP" / source archive (wrong top-folder name, includes dev files).

```sh
composer build          # or: bash bin/build-zip.sh [git-ref]
```

This runs `git archive` from `HEAD` (honouring `.gitattributes` `export-ignore`),
stages the tree under a single top folder named for the slug, zips it to
`dist/divine-apparitions-uploads-proxy-<version>.zip`, and **verifies** the result:
a single top folder, `readme.txt` + the header file at its root, a real
`Plugin Name:` header, and no macOS cruft or dev files. The script exits non-zero
if any check fails — if it prints `OK`, that exact zip is safe to upload.

Optional: confirm against the same checks WordPress.org runs by extracting the zip
into a `divine-apparitions-uploads-proxy/` folder (the `.org` slug) and running
Plugin Check, e.g. `wp plugin check divine-apparitions-uploads-proxy`. The text
domain matches the slug, so there should be **no** `WordPress.WP.I18n.TextDomainMismatch`
and **no** readme or plugin-header "cannot find" errors (see ADR-0003).

## Version bump checklist (every release)

Three version markers must agree:

1. `Version:` header in `divine-apparitions-uploads-proxy.php`
2. `const VERSION` in `divine-apparitions-uploads-proxy.php`
3. `Stable tag:` in `readme.txt` (the WordPress.org format)

Then:

4. Move `CHANGELOG.md` `[Unreleased]` items under the new version and add the
   `compare/` link at the bottom.
5. Tag the release and publish it on GitHub: `git tag vX.Y.Z`, push the tag, then
   create a GitHub Release for it. Publishing the Release triggers `deploy.yml`,
   which pushes `trunk` + `tags/X.Y.Z` to WordPress.org SVN automatically.

> Known drift to reconcile at the next release: `readme.txt` `Stable tag` may lag
> the plugin `Version` — verify all three markers match before tagging.

## New WordPress core release (compatibility routine)

Run this whenever WordPress ships a new major or minor core version. If nothing
breaks, the result is a **readme-only** update with no plugin version bump.

1. **CI core matrix.** Check that the `integration` job in `ci.yml` is green. It
   runs the wp-env suite on WordPress 6.5 (the `Requires at least` floor), latest
   stable and trunk. Trunk is advisory (`continue-on-error`). Re-run it on
   `master` if the last run predates the core release, so that "latest" resolves
   to the new version. The `latest` leg covers a GA release automatically, so it
   needs no new leg. To prove a beta or RC before GA, temporarily add a leg
   pinned to that pre-release.
2. **Local wp-env on the new core.** `.wp-env.json` pins `"core": null`, so
   `WP_ENV_HOME=../.wp-env npx wp-env start --update` pulls the new release.
   Confirm it with `WP_ENV_HOME=../.wp-env npx wp-env run cli wp core version`,
   then run `WP_ENV_HOME=../.wp-env npm run test:integration`, `composer check`
   and `composer build` (which must print `OK`). Run Plugin Check on the built
   zip, extracted into a `divine-apparitions-uploads-proxy/` folder (see
   "Building the upload package"). Expect exactly one error before the bump,
   `outdated_tested_upto_header`, and 0 errors and 0 warnings after it.
3. **If everything is green: readme-only bump.** Set `Tested up to:` in
   `readme.txt` to the new core version. Do **not** touch `Stable tag` or the
   plugin `Version`. Add a `### Compatibility` entry under `[Unreleased]` in
   `CHANGELOG.md`. On push to `master`, `assets.yml` (which also triggers on
   `readme.txt`) pushes the readme to SVN `trunk` and `tags/<Stable tag>`. No
   GitHub Release is needed. The asset action fails with exit 1 if any other
   shipped file differs from SVN `trunk`, so this path can never ship code by
   accident. The readme-only path therefore works only while `master`'s shipped
   files still match the last release. If `master` holds unreleased shipped code,
   the action deploys nothing (readme and assets included), so fold the
   `Tested up to` bump into the next patch release instead. Any push to `master`
   that touches `readme.txt` goes live on WordPress.org immediately, in `trunk`
   and `tags/<Stable tag>`, so never describe unreleased features in `readme.txt`
   ahead of a release.
4. **If anything breaks:** do not bump `Tested up to`. Fix it on `master` and cut
   a patch release through the version bump checklist above. Bump `Tested up to`
   in that same release.

## GitHub

Canonical repo: **`github.com/divineapparitions/wp-uploads-proxy`** (the Divine
Apparitions org). Releases are cut from `master`.

## WordPress.org (when publishing there)

**Plugin slug: `divine-apparitions-uploads-proxy`** (not `wp-uploads-proxy`). The
slug is the installed folder name and the `.org` permalink
(`wordpress.org/plugins/divine-apparitions-uploads-proxy/`), and WordPress.org
requires it to equal the plugin **Text Domain** — which is
`divine-apparitions-uploads-proxy` throughout the code. The GitHub repo is named
`wp-uploads-proxy`; the `.org` slug deliberately differs and that is fine.

> Gotcha: `10up/action-wordpress-plugin-deploy` defaults its `slug` to the GitHub
> repository name (`wp-uploads-proxy`); `deploy.yml` already sets
> `slug: divine-apparitions-uploads-proxy` explicitly so it targets the right repo.
> When validating locally with Plugin Check, extract into a folder named
> `divine-apparitions-uploads-proxy/` too, so the checker derives the matching text
> domain.

The `.org` plugin directory is SVN-based, separate from Git. Recommended
automation:

- Submit the plugin once for review to obtain the SVN repository. (Done — approved
  2026-07-01; the first release, 0.11.1, was uploaded to SVN manually.)
- `.github/workflows/deploy.yml`: when a **GitHub Release is published**,
  `10up/action-wordpress-plugin-deploy` (pinned to a commit SHA) builds the package
  per `.distignore` and pushes it to SVN `trunk` and `tags/X.Y.Z`. The `.org` slug
  is set to `divine-apparitions-uploads-proxy` (the action otherwise defaults to the
  GitHub repo name), and a leading `v` on the tag is stripped so the SVN tag matches
  `readme.txt` `Stable tag`.
- `.github/workflows/assets.yml`: on push to `master` touching `.wordpress-org/`
  or `readme.txt` (or via `workflow_dispatch`),
  `10up/action-wordpress-plugin-asset-update` (pinned to a commit SHA) pushes the
  `.org` page assets (banner, icon, screenshots) to the SVN `assets/` directory
  (outside `trunk`), and `readme.txt` to SVN `trunk` and `tags/<Stable tag>`. It
  exits 1 if any other shipped file differs from `trunk`. Put the images in
  `.wordpress-org/` — see its `README.md` for names and sizes. `.wordpress-org/`
  is excluded from `.distignore` and `.gitattributes`, so it is never copied into
  `trunk` or the shipped package.
- Both workflows require the `SVN_USERNAME` and `SVN_PASSWORD` repository secrets
  (Settings → Secrets and variables → Actions).
- Because there are no runtime dependencies, the build needs no `composer install`
  for the shipped package — `autoload.php` + `src/` are all that run.

> Status: **0.11.1 is live** at `wordpress.org/plugins/divine-apparitions-uploads-proxy`
> (first release uploaded via SVN manually). The asset pipeline is validated — a
> `workflow_dispatch` run of `assets.yml` deployed to SVN `assets/` successfully.
> Future releases publish through `deploy.yml` on a GitHub Release.

> To cut a release: bump the version markers (checklist above), commit, then
> publish a GitHub Release tagged `X.Y.Z` (or `vX.Y.Z`) — `deploy.yml` does the SVN
> push. If unsure, validate first with the workflow's `dry-run` option.
