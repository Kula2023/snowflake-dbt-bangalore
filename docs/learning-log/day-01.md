# Day 1 — Environment setup (Phase 0)

## Date
2026-12-21

## Goal
Set up a reproducible Python + dbt environment and initialize version control for the Bangalore Airbnb analytics project.

## Done
- Verified Python 3.12.10 (Microsoft Store build)
- Created project folder and virtual environment (`.venv`)
- Created `requirements.txt` with pinned direct dependencies:
  - `dbt-snowflake==1.12.4`
  - `dbt-core==1.10.13`
  - `snowflake-connector-python`
  - `python-dotenv`
- Installed packages into `.venv` and verified with `dbt --version`
- Created `.gitignore` to exclude secrets, `.venv`, logs, targets, and raw data
- Installed Git, initialized local repo, configured identity, and committed Day 1 baseline

## Commands I ran
- `python -m venv .venv`
- `.venv\Scripts\activate.bat`
- `python -m pip install -r requirements.txt --timeout 120 --retries 10`
- `python -m pip show dbt-snowflake dbt-core`
- `dbt --version`
- `git init`
- `git add .gitignore requirements.txt docs/`
- `git commit -m "chore: day 1 — python venv + dbt-snowflake 1.12.4 environment"`

## Concepts I learned
- Virtual environments isolate project dependencies from system Python.
- `requirements.txt` pins versions so a fresh clone reproduces the same environment.
- `dbt-core` is the framework; `dbt-snowflake` is the adapter that connects dbt to Snowflake.
- Adapter constraints can allow beta versions of `dbt-core`, so pinning `dbt-core==1.10.13` explicitly keeps the setup stable.
- `pip` is both an executable stub (`pip.exe`) and a module (`python -m pip`). Running through `python -m pip` works even when Windows blocks the `.exe` stub.
- `dbt` works as a console-script entry point once allowed by Windows security.
- `.gitignore` must be committed before staging files so `.venv`, `.env`, and `profiles.yml` never enter Git history.

## Blockers / fixes
- **Python missing/reinstalled** -> installed Python 3.12.10.
- **Windows App Execution Alias hijacked `python`** -> disabled `python.exe` / `python3.exe` aliases in Settings.
- **Device Guard blocked `.venv\Scripts\pip.exe`** -> used `python -m pip ...` instead.
- **pip network timeout downloading `botocore`** -> retried with `--timeout 120 --retries 10`.
- **pip initially resolved beta `dbt-core` (1.13.0b1)** -> pinned `dbt-core==1.10.13`.
- **`rpds` DLL blocked by Windows Smart App Control** (`ImportError: DLL load failed while importing rpds`) -> turned Smart App Control Off; then `dbt` worked.
- **`python -m dbt.cli` / `python -m dbt.cli.main`** do not execute the CLI directly -> used `dbt` command directly.
- **Git not installed** -> installed Git for Windows and verified `git --version`.

## Next
- Day 2: Snowflake trial account, warehouse/database/role SQL, `profiles.yml`, `dbt init`, and `dbt debug`.