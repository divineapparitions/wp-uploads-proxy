# Testing, lint and static analysis

<!-- init-discovery:begin id="body" -->
## Fast loop (host PHP, no WordPress boot)
```sh
composer install          # once; dev tooling only
composer lint             # PHPCS: WPCS-Extra security sniffs on a PSR-4 OOP profile (phpcs.xml.dist)
composer lint:fix         # phpcbf
composer analyze          # PHPStan 2 + szepeviktor/phpstan-wordpress (phpstan.neon.dist)
composer test             # PHPUnit unit suite (phpunit.xml.dist), Brain Monkey mocks, no WP
composer check            # lint + analyze + test, which is the same gate CI runs
```
- Unit tests live in `tests/Unit/`, mirroring `src/`, with helpers in `tests/Support/`. They test the WordPress-free decision cores.
- Local overrides go in `phpcs.xml`, `phpstan.neon` or `phpunit.xml`. These are gitignored.

## Integration (real WordPress in Docker via wp-env)
```sh
npm install                                                         # once (@wordpress/env ^10)
WP_ENV_HOME=../.wp-env npm run env:start   # only if containers are down
WP_ENV_HOME=../.wp-env npm run test:integration
WP_ENV_HOME=../.wp-env npm run env:stop    # optional
```
- This runs `vendor/bin/phpunit -c phpunit-integration.xml.dist` inside the `tests-cli` container. Docker must be running.
- Suites live in `tests/Integration/`: CLI, Diagnostics page, Download happy path, Hotlink, Miss fallback,
  Permalink notice and Uninstall. The Origin is mocked with `pre_http_request`, so no network is needed.
  As of the last run in 2026-06 there were 43 tests, all passing.
- `vendor/` must exist on the host, because the container uses the mounted repo's `vendor/bin/phpunit`.
- CI runs this suite across a core matrix (the `integration` job in `ci.yml`: 6.5, latest, trunk). To run against another core locally, write a gitignored `.wp-env.override.json` such as `{"core":"WordPress/WordPress#6.5"}`, run `wp-env start --update`, and delete the file and run `--update` again afterwards.

## WordPress Plugin Check
- CI runs `WordPress/plugin-check-action@v1` against the `git archive` package, extracted into a folder named
  for the slug. Errors fail the build; warnings don't.
- To run it locally, extract the `composer build` zip into a `divine-apparitions-uploads-proxy/` folder inside
  a WordPress install and run `wp plugin check divine-apparitions-uploads-proxy`. The folder name matters:
  Plugin Check derives the expected text domain from it.

## Rules
- **PHPUnit stays on `^9.6`.** The WordPress core test suite that wp-env runs still uses a PHPUnit 9 API, so don't upgrade to 10 (see `CONTEXT.md`).
- There is no Playwright or E2E suite in this repo. The plugin exists to *support* other sites' Playwright runs.
<!-- init-discovery:end id="body" -->
