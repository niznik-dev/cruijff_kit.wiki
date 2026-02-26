# Beta Readiness

Assessment of what cruijff_kit needs to move from alpha (v0.1.x) to beta (v0.2.0). Generated 2026-02-26 from a codebase audit.

**Current status: solidly mid-alpha.** Core workflows are functional and battle-tested through real experiments. The gaps are mostly around developer experience and reproducibility guardrails, not functionality.

## What's Already Strong

| Area | Notes |
|------|-------|
| Core workflow (design, scaffold, run, analyze) | Working end-to-end, used in multiple real experiments |
| Test suite | 382 tests across 11 files; good coverage on core tools (`setup_finetune`, `setup_inspect`, scorers, metrics) |
| Skills documentation | All 7 primary skills have SKILL.md files; run-experiment has modular sub-docs for each workflow phase |
| Data governance tiers | Red/yellow/green system implemented with CLAUDE.md gatekeepers |
| `claude.local.md` template | Comprehensive coverage of cluster settings, SLURM, conda, paths |
| Package structure | Proper `pyproject.toml` with build-system, extras, pytest config |
| Error handling (core tools) | Specific exceptions with helpful messages in setup_finetune, setup_inspect, config_recipe_loader |
| CI/CD | PR tests and nightly tests via GitHub Actions |

## Must-Have for Beta

These are items that would undermine confidence in a beta release if left unaddressed.

### 1. Add linting and formatting

**Current state:** No ruff, no black, no pre-commit hooks. Code style is convention-only.

**What to do:**
- Add `[tool.ruff]` config to `pyproject.toml`
- Add ruff lint + format check to CI
- Consider pre-commit hooks

### 2. Pin major dependency versions

**Current state:** `torch`, `torchtune`, `torchao`, `datasets`, `peft`, `wandb` have no version constraints in `pyproject.toml`. The Makefile immediately upgrades torchtune to nightly after install, bypassing the declared version.

**What to do:**
- Add floor versions for all major dependencies
- Document the torchtune-nightly situation explicitly
- Consider generating a lock file for reproducible installs

### 3. Fix or quarantine `utils/llm_utils.py`

**Current state:** Zero tests, known bug ([#234](https://github.com/niznik-dev/cruijff_kit/issues/234)), no docstrings, inline TODOs. This is the weakest module in the codebase.

**What to do:**
- Add tests and docstrings, or
- Mark it explicitly as experimental/internal, or
- Refactor into smaller, tested modules

### 4. Add missing `tqdm` dependency

**Current state:** `tqdm` is imported in `llm_utils.py` but not declared in `pyproject.toml`.

**What to do:** Add `tqdm` to the dependencies list.

### 5. Land Issue #325 (standardize artifact locations)

**Current state:** Plan written, branch exists. Standardizing where experiment outputs go matters for reproducibility and for other researchers finding results.

**What to do:** Complete the existing plan and merge.

### 6. Update CHANGELOG

**Current state:** Only 2 entries (v0.1.0 and v0.1.1). Significant work has shipped since then: GPU-agnostic constraints, training steps guard, analyze-experiment skill, multi-model support improvements, and more.

**What to do:** Backfill notable changes since v0.1.1 and prepare a v0.2.0 section.

## Nice-to-Have for Beta

These would strengthen confidence but aren't blockers.

| Item | Notes |
|------|-------|
| Pre-commit hooks | Automate lint/format on commit |
| Coverage gate on PRs | Even a low bar (60%) catches regressions; coverage workflow exists but is manual-only |
| Tests for `heterogeneity/` module | Currently untested; has a bare `except:` that silently swallows errors |
| Tests for remaining utils | `run_names.py`, `spot_check.py`, `logger.py` have no tests |
| Lock file | `pip freeze` output or similar for reproducible environments |
| Fix bare `except:` in `heterogeneity_report.py` | Line 48 catches all exceptions and sets `auc = np.nan` silently |
| Type hints consistency | Some functions have them, many don't; not a blocker but helps IDE support |

## Out of Scope for Beta

These are noted in CLAUDE.md as planned capabilities but are not blocking a beta release:

- DSPy prompt engineering integration (not yet implemented)
- DSPy agentic systems integration (not yet implemented)
- PyPI release (install is `pip install -e .` from repo, which is fine for beta)
- Technical enforcement of data tier access (currently relies on Claude following CLAUDE.md instructions)

## Proposed Milestone: v0.2.0-beta

When all must-have items are complete, update:
1. Version in `pyproject.toml` to `0.2.0`
2. README badge from `alpha` to `beta`
3. CLAUDE.md project status from "Alpha" to "Beta"
4. CHANGELOG with full v0.2.0 notes
5. Tag and release per [Release Process](Release-Process)
