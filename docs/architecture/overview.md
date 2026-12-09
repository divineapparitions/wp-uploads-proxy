# Architecture overview

<!-- init-discovery:begin id="body" -->
**What it is.** A single WordPress plugin. Its display name is *Divine Apparitions Uploads Proxy* and its
WordPress.org slug and text domain are `divine-apparitions-uploads-proxy`. On a non-production site, it serves
uploads files that are missing locally by fetching them from a remote **Origin**. The point is that a site
running on a pulled production database (and running Playwright E2E tests) gets working images without a copy
of `wp-content/uploads`. It's a plugin repo, not a site: there is no theme, no CPT, no blocks and no REST route.

**Canonical in-repo docs — read these, don't duplicate them:**
- `CONTEXT.md`: the domain language (Origin, Miss, Download/Hotlink mode, Derivative, Negative cache) and every design decision.
- `README.md`: configuration constants, filters, WP-CLI and the project layout.
- `docs/adr/0001…0003`: request interception, constants-first config, and the brand-led public name.
- `docs/releasing.md`: packaging and the WordPress.org release process.

## Stack
- PHP **8.2+** with WordPress **6.5+**. `readme.txt` says `Tested up to: 7.2`. CI runs on PHP 8.2, 8.3 and 8.4, and the integration suite runs on WordPress 6.5, latest and trunk.
- Namespaced PSR-4 OOP under `DivineApparitions\UploadsProxy\`, using strict types and enums.
- **No runtime Composer dependencies.** `autoload.php` is a hand-rolled PSR-4 loader, so the plugin runs from a plain zip with no build step.
- Composer is used for dev tools only: PHPUnit `^9.6` with Brain Monkey and polyfills, PHPStan 2 with the WordPress extension, and WPCS 3 with PHPCompatibility-WP.
- npm is used only for `@wordpress/env`, which hosts the integration tests.

## Entry points
- `divine-apparitions-uploads-proxy.php` holds the plugin header and the `const VERSION`. It checks the PHP and WordPress versions, loads `autoload.php`, then boots `Plugin`.
- `src/Plugin.php` is a thin orchestrator. It builds each `Registrable` component, and each component registers its own hooks.
- Hooks: `template_redirect` (the proxy itself, in `Proxy/RequestHandler`), `admin_menu`, `admin_init`, `admin_post_*` (the settings page and Origin probe), and two `admin_notices` (permalink and environment warnings).
- Public filters: `uploads_proxy_is_allowed_file` and `uploads_proxy_origin_timeout`.
- WP-CLI: `wp uploads-proxy status|clear-cache` (`src/Cli/Command.php`).
- `uninstall.php` removes the option, the counters and the Negative-cache transients, on every site under multisite. It **never** deletes media.

## Source map (`src/`)
| Dir | Role |
|---|---|
| `Config/` | Constants → env → DB → off resolver (`ConstantsFirstResolver`), `EffectiveConfig`, `Mode`, `BasicAuth`, environment seam |
| `Proxy/` | `RequestHandler` (glue), `UploadsScope` (WordPress-free path/scope/allow decision), `OriginClient`/`OriginFetcher`, `FileWriter` (temp file + atomic rename), `HttpResponder` |
| `Admin/` | Diagnostics-first `SettingsPage`, `OriginProbe`, permalink and environment notices (decision + renderer pairs) |
| `State/` | `Counters`, `NegativeCache`, `Uninstaller` |
| `Settings/` | `Settings`, the only place option keys live |
| `Cli/` | WP-CLI command + `CommandRunner` |

**Design pattern used throughout:** the plugin separates decisions from WordPress calls. A WordPress-free
"decision core" holds the logic and is unit-tested without booting WordPress. Thin "glue" classes are the only
code that calls WordPress, and they're covered by integration tests. Follow this pattern when adding features.

**Safety rails:** the proxy is inert when `wp_get_environment_type()` is `production`, and stays off until an
Origin is configured. Path traversal is contained to the uploads basedir. Fetches only go to the configured
Origin host (no SSRF). Executable extensions are hard-denied.
<!-- init-discovery:end id="body" -->
