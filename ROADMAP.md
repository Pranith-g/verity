# Roadmap

This roadmap describes intended work, not a promise of delivery dates. Each item is deliberately
small enough to discuss in one issue and deliver in one focused pull request.

## Now: reliability and contributor experience

- [ ] **Document API error responses** — add representative 4xx/5xx responses to the FastAPI
  OpenAPI metadata and test the documented contract. *Scope: `backend/app/api/`, API tests.*
- [ ] **Add frontend test helpers** — create a shared render utility and migrate the existing unit
  tests without changing production behavior. *Scope: `frontend/src/test/`, `*.test.ts`.*
- [ ] **Make the Python setup reproducible** — document supported Python versions and add a lock or
  constraints strategy appropriate for the project. *Scope: backend packaging and docs only.*
- [ ] **Add an accessibility smoke check** — verify keyboard navigation and accessible names on the
  Studies page. *Scope: frontend tests and any necessary semantic markup.*

## Next: safer operations

- [ ] **Add database migrations** — introduce Alembic with an initial migration that matches the
  current SQLAlchemy models, plus an upgrade test. *Scope: backend database setup and tests; no
  schema redesign.*
- [ ] **Test Postgres in CI** — run the existing backend suite once against a disposable Postgres
  service. *Scope: GitHub Actions and test configuration.*
- [ ] **Add API-key configuration guidance** — document production key rotation and make missing or
  invalid-key responses consistent. *Scope: configuration, API docs, and tests.*

## Later: product capability

- [ ] **Export a study** — add a documented endpoint to export a study, its runs, and stop-rule
  history as CSV or JSON, with authorization and integration tests. *Scope: API/service layer;
  no frontend import flow.*
- [ ] **Improve high-dimensional guidance** — show an explicit in-product warning when a requested
  study exceeds the supported two-input workflow. *Scope: validation/copy and frontend display.*
- [ ] **Dataset contribution guide** — specify provenance, licensing, validation, and metadata for
  new real-data grids. *Scope: `datasets/README.md` and a validation script.*

## Contribution labels

Maintainers should apply `good first issue` to the ready-to-pick-up tasks in
[docs/good-first-issues.md](docs/good-first-issues.md), `help wanted` to tasks needing more hands,
and an area label (`backend`, `frontend`, `docs`, or `ci`) to every roadmap issue.
