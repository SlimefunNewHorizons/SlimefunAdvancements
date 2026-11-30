# CI status (archived repository)

Reviewed 2026-11-30.

- The README marks this repository as archived; the maintained one is `SlimefunAdvancements-Igdrassil`.
- On `main` the build and tests are skipped through `.github/ci-skip`: `com.github.balugaq:JustEnoughGuide:67995bd0f9` cannot be resolved from any configured repository (run 46346187628).
- The security jobs in `ci.yml` stay enabled. A green run does **not** mean the code compiles.
- To restore the build: fix the dependency and delete `.github/ci-skip`.

Org-wide overview: `docs/auditorias/CI_STATUS_ORG_20261130.md` in the private `ai-hub` repository.
