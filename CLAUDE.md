# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

HPI ("Human Programming Interface") is a Python package named `my` (PyPI name `HPI`) — a collection of data-access modules that unify personal data (social networks, health, location, browser history, messaging, etc.) into Python objects. Each `my.*` module locates raw data exports on disk, parses them, and exposes typed accessor functions.

## Commands

Everything runs through `tox` (see `tox.ini`; CI runs the same envs via `.github/workflows/main.yml`):

- `tox -e ruff` — lint (or directly: `python3 -m ruff check src/`)
- `tox -e tests-core` — core tests with minimal deps (pytest over `my.core`)
- `tox -e tests-all` — all tests; installs many module deps first
- `tox -e mypy-core` / `tox -e mypy-misc` — type checking (core / known-compliant modules)
- Single test: pass pytest args after `--`, e.g. `tox -e tests-core -- -k test_name`

Running pytest directly requires the testing deps (`pip install -e .[testing]`) and **must** use `--import-mode=importlib`, e.g.:

    python3 -m pytest --import-mode=importlib --pyargs my.core -k test_name

The `hpi` CLI (`my.core.__main__`) is the user-facing entry point: `hpi doctor`, `hpi modules`, `hpi config check`, `hpi module install <my.module>`.

## Architecture

- Source lives in `src/my/` (the root `my` is a symlink to it). `my` is a **namespace package**: no `__init__.py` at the `my/` level, so users can overlay/override modules from their own repositories (see `doc/OVERLAYS.org`). This is why `conftest.py` monkeypatches pytest's package resolution and why `--import-mode=importlib` is required.

- **`my.core`** is the framework everything else uses: `get_files` (input file discovery), `Res[T]`/`unwrap` (errors as values — modules yield exceptions rather than raising), `make_logger`, `stat`/`Stats` (module health checks used by `hpi doctor`), `make_config` (dataclass-based config), cachew caching integration (`my.core.cachew`), and the CLI. `my.core.compat` holds cross-version shims. Files that aren't data modules set `__NOT_HPI_MODULE__`.

- **User config**: `my.config` is *not* in this repo (only a stub). At import time `my/core/init.py`/`preinit.py` prepend the user's config dir (`~/.config/my` or `MY_CONFIG` env var) to `sys.path` so the real `my.config` shadows the stub. Data modules do `from my.config import <module> as user_config` and normalize it via `make_config`. Tests run with `MY_CONFIG=nonexistent` to exercise fallbacks.

- **Module patterns** (`doc/MODULE_DESIGN.org`): multi-source modules (e.g. `my/location`, `my/github`) have an `all.py` that merges every source, `common.py` for the shared schema/merge helpers, and one file per source. `all.py` uses the `@import_source` decorator (`my.core.source`) so a missing source's dependencies degrade to a warning instead of an ImportError. Simpler data sources are single files.

- Many modules are thin adapters over separately-installed export packages (rexport, ghexport, hypexport, ...) — installed on demand with `hpi module install my.reddit.rexport`. Third-party deps for modules are deliberately *not* in core dependencies; import them lazily inside the module.

## Conventions

- Python ≥ 3.9 compatibility is required (CI tests 3.9–3.13 on Linux/macOS/Windows).
- No auto-formatters (per `doc/CONTRIBUTING.org`): don't reformat existing code, don't disturb vertically-aligned code, no arbitrary line-length wrapping. Ruff rules in `ruff.toml` are the lint contract.
- Tests live next to the code (`src/my/core/tests`, `src/my/tests`) plus `tests_misc/`; `pytest.ini` discovers all `*.py` files.
- Backwards compatibility for user configs/modules matters: deprecations go through `my.core.warnings` / `my.core.hpi_compat` rather than hard removals.
