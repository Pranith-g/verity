# Contributing to Verify, Don't Chase

Thanks for helping improve the project. Contributions to the Python API, React app,
documentation, tests, and datasets are welcome.

## Before you start

- Read the [Code of Conduct](CODE_OF_CONDUCT.md).
- Search existing issues and pull requests before opening a new one.
- For work beyond a small bug fix, open an issue first so the approach can be agreed on.
- New contributors can start with the tasks in [Good first issues](docs/good-first-issues.md).

## Local setup

The API requires Python 3.11 or later; the web app uses Node.js 22 in CI.

```bash
# API
cd backend
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -e ".[dev]"
ruff check .
ruff format --check .
pytest -q

# Web app (from the repository root)
cd frontend
npm ci
npm run typecheck
npm test
npm run build
```

## Making a change

1. Create a focused branch from the default branch.
2. Keep the change small and include tests for changed behavior.
3. Run the relevant checks above before opening a pull request.
4. Update user-facing documentation when behavior, setup, or API contracts change.
5. Open a pull request using the provided template.

Use clear names, keep public API changes backwards-compatible where practical, and avoid bundling
unrelated refactors with a feature or fix. The numerical core should remain independent of HTTP
and database concerns; see the layout section in the README.

## Reporting security issues

Please do not open public issues for suspected vulnerabilities. Contact the maintainers privately
through the repository's security advisory feature, if enabled, with a minimal reproduction and
impact details.

## License

By contributing, you agree that your contributions are licensed under the [MIT License](LICENSE).
