# Local workspace (the three sibling folders)

<!-- init-discovery:begin id="body" -->
Work on this plugin spans three sibling directories (all under one parent folder), plus a shared wp-env state dir `../.wp-env`:

| Folder | What it is | Role |
|---|---|---|
| `wp-uploads-proxy/` | **This git repo.** Remote: `github.com/divineapparitions/wp-uploads-proxy` (private), default branch `master` | Where all development happens; the source of truth |
| `.wp-env/` | Shared `WP_ENV_HOME` for `@wordpress/env` (Docker images, the WordPress core copy, the tests install) | Hosts the **automated integration tests** |
| `wp-test-site/` | A plain DDEV WordPress site (nginx-fpm, PHP 8.4, MariaDB 11.8) at `https://wp-test-site.ddev.site` | **Manual click-testing** in a real browser |
| `wp-uploads-proxy-svn/` | SVN working copy of `https://plugins.svn.wordpress.org/divine-apparitions-uploads-proxy` (`trunk/`, `tags/`, `assets/`) | Used once, for the manual 0.11.1 upload; now a fallback and an inspection tool |

## wp-env (automated integration tests)
- `.wp-env.json` uses `"core": null` (latest WordPress), PHP 8.2 and `"plugins": ["."]`. It mounts this repo
  live, so there's no copying. Inside the container the plugin sits at `wp-content/plugins/wp-uploads-proxy`,
  named after the repo folder rather than the slug. The `test:integration` npm script hard-codes that path.
- The tests environment sets `WP_ENVIRONMENT_TYPE=local`, so the production guard doesn't make the proxy inert.
- Always prefix commands with the shared home so the existing containers are reused:
  `WP_ENV_HOME=../.wp-env npm run …` (the README shows the relative form `WP_ENV_HOME=../.wp-env`).
- The containers persist between sessions. `npm run env:start` is only needed if they've been stopped (for example after a Docker restart).
- Run wp-cli against this env with `wp-env run cli wp …` (dev site) or `wp-env run tests-cli wp …` (tests site).

## DDEV `wp-test-site` (manual testing)
- **Purpose:** a general sandbox for manually testing *any* local plugin in progress, not just this one.
- **On purpose, plugins are not symlinked into it.** A symlink would mirror work in progress. The goal is to
  test a plugin as it stood at a specific point, such as a release candidate.
- **Recommended practice:** install the built zip, which is exactly what users get from WordPress.org:
  ```sh
  # in the dev repo
  composer build                       # → dist/divine-apparitions-uploads-proxy-<ver>.zip, must print OK
  # in ../wp-test-site
  ddev wp plugin install /path/to/dist/divine-apparitions-uploads-proxy-<ver>.zip --force --activate
  ```
  This installs into `wp-content/plugins/divine-apparitions-uploads-proxy/`, the real slug folder. Delete the old
  `wp-content/plugins/wp-uploads-proxy/` clone first so two copies of the plugin can't both be active.
  To test a specific commit, run `bash bin/build-zip.sh <git-ref>`.
- This is a stock classic WordPress install (`wp-config.php` + `wp-config-ddev.php`) with no Composer. Run wp-cli with `ddev wp …` from inside `wp-test-site/`.
- The plugin lives at `wp-content/plugins/wp-uploads-proxy/`. It is a **separate git clone, not a symlink or mount**, so it doesn't follow your work in the dev repo. See gotchas.
- `wp-config.php` defines no `UPLOADS_PROXY_*` constants. Any Origin configuration lives in the DB option set from the settings page, or in DDEV `web_environment`.
- An Origin is required for the proxy to do anything. It's best set through DDEV `web_environment` (for example
  `UPLOADS_PROXY_ORIGIN=https://<a-public-wp-site>`) in `.ddev/config.yaml`, then `ddev restart`, so the setting
  survives DB resets. The site must also not be `production`. DDEV's WordPress config typically marks it as
  `development`; check with `ddev wp eval 'echo wp_get_environment_type();'`.

> TODO(human): which Origin should `wp-test-site` use for Uploads Proxy testing? Nothing is configured yet.

## SVN checkout
- `svn info` shows the URL `^/divine-apparitions-uploads-proxy`. The local copy is at an old revision
  (3592837, from 2026-07-01), so run `svn up` before relying on it.
- Remote state (snapshot, 2026-12-08): `tags/0.11.1/` exists, `trunk/` is 0.11.1, and `assets/` contains only `README.md`.
- Normal releases **don't use this folder**. `deploy.yml` pushes to SVN from GitHub Actions. Only commit from
  here by hand if CI is unavailable, and that needs your WordPress.org SVN password.
<!-- init-discovery:end id="body" -->
