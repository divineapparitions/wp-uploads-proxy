# AGENTS.md — Divine Apparitions Uploads Proxy

Agent and maintainer orientation. Tracked in git but **never shipped** (`/AGENTS.md` is in `.distignore` and `.gitattributes` `export-ignore`).

<!-- init-discovery:begin id="must-knows" -->
## Operational must-knows
- **What this is:** a WordPress **plugin** repo, not a site. PHP 8.2+, WordPress 6.5+, current version **0.11.1**, live on WordPress.org.
- **Slug and text domain:** `divine-apparitions-uploads-proxy`. The repo and folder are named `wp-uploads-proxy`. Internal identifiers keep the `uploads_proxy` prefix on purpose (ADR-0003).
- **Runtime:** there's no build step and no runtime Composer. `autoload.php` loads `src/`, and `vendor/` holds dev tools only.
- **Lint/analyze/unit:** `composer check` (or `composer lint`, `composer analyze`, `composer test`), run on the host.
- **Integration tests (Docker):** `WP_ENV_HOME=../.wp-env npm run test:integration`. Run `npm run env:start` first (with the same prefix) only if the containers are down.
- **wp-cli:** `wp-env run cli wp …` for the wp-env site. For the manual DDEV site, run `ddev wp …` from inside the sibling `../wp-test-site`.
- **Manual testing:** `wp-test-site` is a sandbox shared by all local plugins. Install a **point-in-time build
  zip** there, never a symlink (which would mirror work in progress): run `composer build`, then
  `ddev wp plugin install <zip> --force --activate`.
- **Build the shippable zip:** `composer build` produces `dist/divine-apparitions-uploads-proxy-<ver>.zip`. It must print `OK`.
- **Deploy:** publishing a GitHub Release triggers `deploy.yml`, which commits to WordPress.org SVN `trunk` and `tags/<ver>`. Pushing to `master` does **not** deploy.
- **Guardrails:**
  - Never `git push`; the maintainer pushes.
  - Don't commit unless asked, and no `Co-Authored-By` trailers.
  - Ask before adding or removing Composer packages.
  - Never upgrade PHPUnit past 9.6.
  - Never Finder-zip the plugin.
  - Never `svn commit` to WordPress.org from the local checkout without explicit approval.
  - Keep the three version markers in sync.
<!-- init-discovery:end id="must-knows" -->

<!-- init-discovery:begin id="at-a-glance" -->
## Architecture at a glance
- The plugin hooks `template_redirect`. When nginx sends a request for a missing uploads file to `index.php`,
  the plugin resolves it against the configured **Origin**. In Download mode (the default) it saves the file
  locally and serves it. In Hotlink mode it redirects with a 302.
- Config resolves in this order: `define()` constant → env var → DB option → off. The proxy is inert on `production`.
- Design pattern: WordPress-free decision cores (`UploadsScope`, `ConstantsFirstResolver`, `Uninstaller` and
  others) are unit-tested with Brain Monkey. Thin glue classes are covered by the wp-env integration tests.
- The domain language and decisions are in `CONTEXT.md`, and the ADRs are in `docs/adr/`. Use the terms from `CONTEXT.md`.
- The workspace has three sibling folders: this repo (development), `../wp-test-site` (a DDEV
  sandbox for manual testing; its current plugin copy is a **stale v0.10.0 clone** to replace with the built zip) and `../wp-uploads-proxy-svn` (the
  WordPress.org SVN working copy, a fallback only).
<!-- init-discovery:end id="at-a-glance" -->

<!-- init-discovery:begin id="pointers" -->
## Read before working here
- Read `docs/architecture/overview.md` before changing anything in `src/`.
- Read `docs/architecture/local-workspace.md` before using wp-env, the DDEV test site or the SVN checkout.
- Read `docs/architecture/testing.md` before running or adding tests.
- Read `docs/architecture/release-and-deploy.md` (and the tracked `docs/releasing.md`) before bumping a version or releasing.
- Read `docs/architecture/gotchas.md` for landmines and the current loose ends.
<!-- init-discovery:end id="pointers" -->
