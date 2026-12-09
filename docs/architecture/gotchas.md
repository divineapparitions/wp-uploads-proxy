# Known gotchas and tech-debt

<!-- init-discovery:begin id="body" -->
## Gotchas
- **Slug ≠ repo name.** The WordPress.org slug and text domain are `divine-apparitions-uploads-proxy`; the
  GitHub repo, the wp-env folder and the DDEV folder are named `wp-uploads-proxy`. Any tool that defaults its
  slug to the repo name (the 10up actions, Plugin Check) must be given the slug explicitly. Run Plugin Check
  locally from a folder named for the slug, or it reports a text-domain mismatch.
- **Internal identifiers keep the old prefix on purpose.** These stay as they are: `uploads_proxy_*`
  options and filters, the `X-Uploads-Proxy` header, `wp uploads-proxy`, `?page=uploads-proxy` (ADR-0003). Don't
  "fix" them; renaming them breaks existing users.
- **Three version markers** must match at release: the header `Version`, the `const VERSION` and `readme.txt`'s `Stable tag`.
- **Finder-zipping the plugin breaks WordPress.org intake.** Always use `composer build`.
- **PHPUnit is pinned to 9.6.** The integration tests break on PHPUnit 10.
- **The proxy is inert on `production`** and on Apache with plain permalinks. If a manual test "does nothing",
  check `wp_get_environment_type()`, the permalinks setting and whether an Origin is configured. The settings
  page shows each value's source.
- **SVG isn't proxied in Download mode** unless a site opts in through `uploads_proxy_is_allowed_file`. Hotlink mode works for SVG.
- **Large files.** Origin responses are buffered in memory and the timeout is 15s. Raise it with `uploads_proxy_origin_timeout`, or use Hotlink mode.
- **wp-env reuse.** Without `WP_ENV_HOME` pointing at the shared `../.wp-env`, wp-env creates a second Docker stack for this project.

## Loose ends / tech-debt (snapshot as of 2026-12-08; verify before acting)
- **The DDEV test site's plugin is stale.** `wp-test-site/wp-content/plugins/wp-uploads-proxy` is a separate
  clone stuck at `4d5f61e`, which is v0.10.0 under the pre-rename name "Uploads Proxy" with the old
  `uploads-proxy.php` main file. Remove it and install the built zip instead (see `local-workspace.md`).
- **`deploy.yml` has never run.** There are no GitHub Releases or git tags yet, so do a dry run before the first real release.
- **There are no WordPress.org store assets.** SVN `assets/` holds only `README.md`, with no icon or banner. Add
  `icon-256x256.png`, `banner-1544x500.png` and similar files to `.wordpress-org/` (the names are listed in its README).
- **`master` is 1 commit ahead of origin** (`e549e55`). The maintainer pushes.
- **The SVN working copy is at an old revision.** Run `svn up` before using it, and ignore the unversioned `.idea/` in it.
- `Tested up to` is `7.2` (since 2026-12-08). When a new WordPress major ships, follow the "New WordPress core release" routine in `docs/releasing.md`.

No other known landmines, per the maintainer (2026-12-08). Add them here as they turn up.
<!-- init-discovery:end id="body" -->
