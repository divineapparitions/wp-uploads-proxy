# Architecture docs

Maintainer and agent reference. Tracked in git, but never shipped: `docs/` is excluded from the plugin package by `.distignore` and `.gitattributes`. The other, canonical docs are
`README.md`, `CONTEXT.md`, `docs/releasing.md` and `docs/adr/`. These docs point at those rather than
repeating them.

<!-- init-discovery:begin id="index" -->
| Doc | What's in it |
|---|---|
| [overview.md](overview.md) | Stack, entry points, hooks, `src/` map, the decision-core/glue pattern, safety rails |
| [local-workspace.md](local-workspace.md) | The sibling folders: the dev repo, the shared wp-env home, the DDEV `wp-test-site`, the SVN checkout |
| [testing.md](testing.md) | Composer lint/analyze/unit loop, wp-env integration tests, Plugin Check |
| [release-and-deploy.md](release-and-deploy.md) | CI workflows, the release checklist, packaging invariants, observed release state |
| [gotchas.md](gotchas.md) | Landmines plus the current loose ends and tech-debt |
<!-- init-discovery:end id="index" -->
