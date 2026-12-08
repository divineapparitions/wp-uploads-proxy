# CI, release and WordPress.org deploy

<!-- init-discovery:begin id="body" -->
`docs/releasing.md` (tracked) is the canonical process. This doc summarises it and records the **observed
state**, which the tracked doc doesn't.

New WordPress core release? Follow the readme-only "New WordPress core release" routine in `docs/releasing.md`.

## Pipelines (`.github/workflows/`)
| Workflow | Trigger | Does |
|---|---|---|
| `ci.yml` | push to `master`/`main`, every PR | PHP 8.2/8.3/8.4 matrix running `composer lint`, `analyze` and `test`, plus the **Plugin Check** job on the `git archive` package, plus the **`integration`** job running the wp-env suite on WordPress 6.5, latest stable and trunk (trunk advisory, `continue-on-error`) |
| `deploy.yml` | **GitHub Release published** | `10up/action-wordpress-plugin-deploy` (pinned SHA, v2.3.0) commits to SVN `trunk` and `tags/<ver>`; a leading `v` is stripped from the tag; `SLUG=divine-apparitions-uploads-proxy`; files filtered by `.distignore` |
| `assets.yml` | push to `master` touching `.wordpress-org/**` or `readme.txt`, or manual dispatch | `10up/action-wordpress-plugin-asset-update` (pinned SHA, v2.2.0) syncs `.wordpress-org/` to SVN `assets/` and `readme.txt` to SVN `trunk` and `tags/<Stable tag>`; exits 1 if any other shipped file differs from `trunk` |

Both SVN workflows read the `SVN_USERNAME` and `SVN_PASSWORD` repo secrets. Both were set on 2026-07-01.

## Cutting a release (checklist)
1. Bump all **three** version markers to the same value: the `Version:` header and the `const VERSION` in
   `divine-apparitions-uploads-proxy.php`, and `Stable tag:` in `readme.txt`. Update `Tested up to:` if needed.
2. Move the `CHANGELOG.md` `[Unreleased]` items under the new version, add the compare link, and update the `readme.txt` `== Changelog ==`.
3. Run `composer check` and `npm run test:integration` (with `WP_ENV_HOME`), then `composer build`. The build script must print `OK`.
4. Commit to `master`, wait for CI to pass, then push.
5. Publish a GitHub Release tagged `X.Y.Z` or `vX.Y.Z`. That triggers `deploy.yml`, which updates SVN.
   - **First real run:** `deploy.yml` has never run, because 0.11.1 went to SVN by hand. Do a dry run first
     by temporarily enabling `with: dry-run: true` in `deploy.yml`.
6. Check `wordpress.org/plugins/divine-apparitions-uploads-proxy/`. The page can take a few minutes to update.

## Packaging invariants
- Only ever upload or deploy what `bin/build-zip.sh` (`composer build`) or `.distignore` produce. **Never** zip
  the folder in Finder, which adds `__MACOSX`/`.DS_Store` and broke the first WordPress.org intake. **Never**
  use GitHub's "Download ZIP".
- What ships: the main file, `autoload.php`, `src/`, `uninstall.php`, `readme.txt` and `LICENSE`.
- What never ships: `vendor/`, `node_modules/`, `tests/`, `docs/`, `AGENTS.md`, `CLAUDE.md`, `bin/` (the shell script fails WordPress.org's application-files check), `.wordpress-org/`, CI and tooling config.
- Keep the `.distignore` list and the `.gitattributes` `export-ignore` list in sync. They are two mechanisms for the same set.
- The slug is `divine-apparitions-uploads-proxy`, not `wp-uploads-proxy`. Every SVN, Plugin Check and 10up step sets it explicitly.

## Observed state (snapshot as of 2026-12-08; verify before acting)
- **0.11.1 is live.** The repo markers, SVN `trunk` and SVN `tags/0.11.1` all say 0.11.1.
- There are **no git tags and no GitHub Releases** yet.
- Local `master` is **1 commit ahead** of `origin/master`: `e549e55` shortens the `readme.txt` changelog. It
  wasn't held back on purpose; it just hasn't been pushed yet (the maintainer pushes). Pushing to `master` does *not*
  deploy; only a Release does.
- `[Unreleased]` in `CHANGELOG.md` holds only internal items (build script, deploy workflows), so there are no user-facing changes yet.
- SVN `assets/` contains only `README.md` (copied from `.wordpress-org/README.md` by the asset action). There is no icon, banner or screenshot yet.
- The 2026-07-01 `assets.yml` push run failed. It was fixed by later commits, and a manual dispatch on the same day succeeded.
<!-- init-discovery:end id="body" -->
