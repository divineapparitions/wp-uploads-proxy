=== Divine Apparitions Uploads Proxy ===
Contributors: philltran
Tags: media, uploads, proxy, staging, development
Requires at least: 6.5
Tested up to: 7.2
Requires PHP: 8.2
Stable tag: 0.11.1
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Proxy missing media to a production origin so staging and local environments don't need a full copy of the uploads directory.

== Description ==

When you pull a production database into a staging or local environment, every media URL points at a file you didn't copy — pages render with broken images and dead file links. Divine Apparitions Uploads Proxy intercepts the request for any *missing* uploads file and resolves it against a configured production **Origin**, so pages render with real media without syncing the entire uploads directory.

Because it works at the request level — hooking `template_redirect` when the web server routes a missing file to `index.php` (nginx `try_files`, used by DDEV, Lando, and Pantheon) — it catches *every* missing upload, including images embedded directly in post content, size derivatives, and `srcset` candidates, not just the URLs WordPress generates for attachments.

It resolves a missing file in one of two modes:

* **Download mode** (default): streams the file from the Origin, saves it into the local uploads directory, and serves it. Every later request is served by the web server, so your local site accumulates exactly the subset of media your tests actually touch — never the whole uploads folder.
* **Hotlink mode** (opt-in): issues a temporary redirect to the file on the Origin, writing nothing locally.

Configuration lives in `wp-config` constants / environment variables (with a database-option fallback), so it survives every database pull and configures itself hands-free in CI. The plugin is inert on production and stays off until an Origin is configured.

Features:

* Request-level interception — resolves content-embedded images, derivatives, and `srcset`, not just attachment URLs.
* Download or Hotlink mode, chosen per environment.
* Optional Basic Auth for fetching from a locked Test/Dev Origin.
* Negative cache so a file genuinely missing on the Origin stops re-hitting it, while transient errors (5xx/timeout) retry on the next request.
* Write hardening: executable file types are refused and paths are contained to the uploads directory.
* Diagnostics settings page showing the effective config and its source, the counters, and a "test Origin connection" button.
* `wp uploads-proxy` WP-CLI command (`status` / `clear-cache`) for scripting setup and reset in CI.
* Inert on production; off until an Origin is configured.

== Installation ==

1. Install the plugin from the **Plugins → Add New** screen, or upload the `divine-apparitions-uploads-proxy` directory to `/wp-content/plugins/`.
2. Activate the plugin through the **Plugins** menu in WordPress.
3. Configure the Origin and mode via a `wp-config` constant or environment variable (recommended — these survive a production database pull and work hands-free in CI), or as a fallback from **Settings → Uploads Proxy**.

== Frequently Asked Questions ==

= Does this download files to my local environment? =

In Download mode (the default), yes — each missing file is fetched from the Origin once, saved into your local uploads directory, and served; every later request is served directly by the web server. In Hotlink mode nothing is written locally — the browser is redirected to the file on the Origin.

= How do I configure it so my settings survive a database pull? =

Set the Origin (and mode, and optional Basic Auth) in a `wp-config` constant or an environment variable. Configuration resolves in the order constant → environment variable → database option → off, so constants/env always win over anything a pulled production database might carry. The settings page is only a fallback for when no constant or env var is set.

= Will it run on production? =

No. When `wp_get_environment_type()` returns `production`, the proxy stays inactive.

= I'm on Apache and nothing happens. Why? =

Request interception needs the web server to route a missing file to `index.php`. On nginx (DDEV, Lando, Pantheon) this always happens. On Apache it only happens with pretty permalinks enabled — the plugin shows an admin notice for this case. Enable pretty permalinks at **Settings → Permalinks**.

= My SVGs are broken in Download mode. Why? =

Download mode only saves files whose type WordPress recognises on a front-end request, and SVG is usually not on that list (the *SVG Support* plugin registers it only for logged-in uploaders). Either add a one-line `uploads_proxy_is_allowed_file` filter to opt SVG in (see the readme/README), or switch to Hotlink mode, which redirects to the Origin and applies no write gate.

= Large files time out in Download mode. Can I fix that? =

The whole file is buffered in memory, so the default Origin timeout is a short 15 seconds. Raise it with the `uploads_proxy_origin_timeout` filter, or use Hotlink mode to avoid downloading large files locally at all.

== Changelog ==

This lists recent, user-facing changes. See `CHANGELOG.md` in the source repository for the full development history.

= 0.11.1 =
* Maintenance release: version bump only, no functional changes.

= 0.11.0 =
* SVGs — and other types WordPress restricts on the front end — can now be proxied in Download mode via a new `uploads_proxy_is_allowed_file` filter. Executable types stay blocked.
* New `uploads_proxy_origin_timeout` filter raises the outbound Origin timeout (default 15s) for large media on a slow link.
* Fixed: a proxied file is now served with HTTP 200 on the first request instead of 404.
* Fixed: Hotlink-mode redirects now work behind page caches such as Pantheon Advanced Page Cache.
* Fixed: filenames with encoded characters (e.g. a space) are now saved and served under their real name.
* Added a settings-screen warning when the proxy is enabled on a production environment.

= 0.10.0 =
* Uninstalling the plugin now removes its own settings and caches. Media already downloaded into the uploads directory is always kept.

= 0.1.0 – 0.9.0 =
* Built up the plugin: request-level interception of missing uploads, Download and Hotlink modes, optional Basic Auth for a locked Origin, the Negative cache, executable-write hardening, the diagnostics settings page with an Origin connection test, the `wp uploads-proxy` WP-CLI command, and the Apache pretty-permalinks notice.
