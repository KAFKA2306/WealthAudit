# Repository Guidelines

## Project Structure & Module Organization

This is a Python 3.10+ household finance application. `src/domain/` holds entities and repository interfaces; `src/use_cases/` contains accounting, forecast, and graph logic; `src/interface_adapters/` implements CSV access; and `src/infrastructure/` provides the CLI, Flask app, and dependency wiring. Data conversion and forecast entry points live in `scripts/`. UI files are in `templates/`, account and classification definitions are in `master/`, and automated checks are in `tests/`. Operational and calculation documentation is under `docs/`.

## Build, Test, and Development Commands

- `uv sync` installs project dependencies.
- `task run` calculates cash flow, balance sheet, and metrics from local CSV inputs.
- `task sync-drive` imports the configured `input.xlsx`, runs calculations and forecasts, then exports `view.xlsx`.
- `task serve` starts the local dashboard at `http://localhost:5000`.
- `task test` installs development dependencies and runs pytest.
- `task lint` runs Ruff and strict mypy checks; `task format` applies Ruff fixes and Black formatting.

For Drive operations, configure `WEALTHAUDIT_DRIVE_DIR`; use `task drive:doctor` to inspect the local workbook setup and `task drive:backup` before changing inputs. See `docs/operations.md` for the complete workflow.

## Coding Style & Naming Conventions

Use four spaces for Python indentation, `snake_case` for functions, variables, and modules, and `PascalCase` for classes. Keep lines within the configured 88-character limit. Format with Black and Ruff; preserve type annotations because mypy runs in strict mode. Keep accounting rules in focused use-case calculators rather than Flask routes or scripts.

## Testing Guidelines

Tests use pytest and follow `tests/test_*.py` naming. Add or update focused tests for changed calculations, input validation, and edge cases; run `task test` before submitting code changes. No repository-wide coverage threshold is configured.

## Commit & Pull Request Guidelines

Recent commits use concise imperative subjects, sometimes with prefixes such as `feat:` or `fix:`. Use a specific subject, for example `fix: preserve current-month graph data`. Pull requests should explain the behavior change and rationale, list checks run, and include screenshots for visible dashboard changes. Call out changes to CSV schemas, workbook sheets, or financial calculations.

## Security & Configuration

Do not commit credentials or personal financial records. Keep the Flask server local-only. Treat Drive workbooks as operational inputs and calculated files as generated outputs; document any changes to sync, backup, or restore behavior.
