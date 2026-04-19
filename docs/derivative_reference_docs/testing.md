# Testing Conventions

**Version:** v0.1 (stub)
**Status:** Stub — expanded as test patterns mature across stages
**Document date:** 2026-04-17

---

## Pytest Configuration

- **Python:** 3.12
- **Runner:** pytest with `pytest-asyncio` (auto mode)
- **Test paths:** `tests/`
- **Markers:** strict mode — all markers must be declared
- **Coverage:** `--cov=app --cov-report=term-missing`, target ≥ 80%
- **Default addopts:** `-q --strict-markers --cov=app --cov-report=term-missing`

## Directory Structure

| Directory | Purpose | External deps allowed |
|---|---|---|
| `tests/unit/` | Unit tests. No live DB, no network. | No |
| `tests/integration/` | Requires live Supabase/DB connection. | Yes |
| `tests/e2e/` | Full request lifecycle tests. | Yes |
| `tests/golden/` | Deterministic golden replay set (YAML fixtures). | DB only |
| `tests/boundaries/` | Boundary enforcement (e.g., no LLM in deterministic). | No |

## Fixture Patterns

- `conftest.py` provides `monkeypatch_env` (autouse) for synthetic `.env`.
- `jwt_secret` fixture returns a synthetic secret for signing test tokens.
- Unit tests use SQLite in-memory engines created per-test for isolation.
- Integration tests use the live Supabase connection string from env.
- Golden tests load YAML case fixtures from `tests/golden/cases/`.

## Naming Conventions

- Test files: `test_{module_name}.py`
- Test functions: `test_{behavior_being_tested}`
- Fixtures: descriptive nouns (`db_session`, `sample_case`, `golden_fixtures`)

## Boundary Tests

`tests/boundaries/test_no_llm_in_deterministic.py` walks every module in
`app/services/deterministic/` and asserts no forbidden imports. Runs in CI
on every PR. Failure blocks merge.

## Coverage Targets

| Stage | Minimum |
|---|---|
| Stage 1 | ≥ 5 passing tests |
| Stage 2 | ≥ 80% line coverage on `app/` |
| Stage 3+ | ≥ 80% maintained, golden replay 100% |
