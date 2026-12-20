# Pull Request

## What and why

<!-- What does this change do, and why is it needed? The diff shows the how. -->

## Linked issues

<!-- Use a closing keyword. Delete this section if there is no issue. -->
Closes #

## Type of change

<!-- Tick one. -->
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change (API, event contract, schema, ports, or bucket names — describe the migration path below)
- [ ] Refactor, no behavior change
- [ ] Documentation only
- [ ] Build, CI, or tooling

## How it was tested

<!-- Commands you ran and what you saw. Include new or updated tests. -->
```text
docker compose config
python3 -m compileall services/ingestion/app services/worker/app services/results-api/app
pytest services/ingestion/tests services/results-api/tests
```

## Checklist

- [ ] `docker compose config` validates the stack definition
- [ ] `python3 -m compileall services/ingestion/app services/worker/app services/results-api/app` compiles cleanly
- [ ] `pytest` passes for affected services (`ingestion`, `results-api`) and tests are added or updated for the change
- [ ] `ruff check` reports no new issues on changed Python
- [ ] Docs updated where behavior or a contract changed (`README.md`, `docs/`)
- [ ] `CHANGELOG.md` `[Unreleased]` updated for user-visible changes (Keep a Changelog + SemVer)

## Notes for reviewers

<!-- Optional: risky areas, tradeoffs, suggested review order, follow-up work. -->
