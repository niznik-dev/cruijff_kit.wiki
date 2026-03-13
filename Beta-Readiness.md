# Beta Readiness

Assessment of what cruijff_kit needs to move from alpha (v0.1.x) to beta (v0.2.0). Generated 2026-02-26 from a codebase audit.

**Current status: solidly mid-alpha.** Core workflows are functional and battle-tested through real experiments. The gaps are mostly around developer experience and reproducibility guardrails, not functionality.

## Discussion on 3-13-26

- What commitments are we making to the user?
  - Not committing to protecting sensitive data
  - `experiment-summary.yaml` is scientifically, but not deterministically, reproducible
- How have we tested/verified these commitments?
- Have a skill that converts tabular data to "book" 📚 format
- A blog with a chocolate bar 🍫 guarantee that also provides a `cruijff-kit` repeatable experiment
- Refactoring the naming conventions
- Audit `run-experiment` skill
- Have clear "checkpoints" for each skill's output so we can check a portion of the workflow
- Automate how to test with Claude (on the web? cowork?)
- Make one pass through each skill and remove *something* (the lowest hanging fruit)
- Remove any remaining orphaned files
- *Not* doing `vllm` or `dspy` (grudgingly added a "not")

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

## Draft CHANGELOG for v0.2.0

Everything that shipped between v0.1.1 (2026-01-08) and now. 151 commits, ~25 PRs, 92 files changed (+12,842 / -1,597 lines). This section is a working draft — update as items land before release.

### Added

**Analysis & visualization**
- analyze-experiment skill with inspect-viz integration, report generation, and per-sample risk plots (ROC, calibration, prediction histograms) (#274, #283, #287)
- analyze-to-pdf skill for converting reports to PDF with `<details>` block expansion (#303)
- Provenance metadata in analysis reports (#298)
- Inspect view commands embedded in reports (#300)
- Future directions as required analysis step

**Metrics**
- ECE, Brier Score, and AUC calibration metrics for risk_scorer (#285)
- Risk calibration error (R-ECE) metric immune to Score.value reduction bug (#305)
- Balanced accuracy and F1 score in summary_binary.py (#265)
- Numeric risk scorer (#330)

**Compute observability**
- GPU metrics capture with dual-source monitoring (nvidia-smi + jobstats) (#319)
- MIG detection, sacct time limit fallback (#324)
- CPU metrics via jobstats integration (#324)

**Model & data support**
- Qwen 2.5 model support with refactored model-specific behavior (#277)
- Base model evaluation with text_completion data format (#260)
- Eval metadata flags: epoch, finetuned, source_model (#255)
- Eval SLURM template and setup_inspect.py renderer (#326)
- Balanced sampling flag for ACS data extraction (#278)
- SUPPORTED_MODELS.md documenting all 7 supported models

**Infrastructure**
- claude.local.md validation with placeholder detection (#280)
- Training step guard with dynamic 3x warmup threshold (#329)
- tqdm_miniters config option replacing TQDM_MININTERVAL env var (#258)

### Changed

- Removed `base_recipe` from default experiment workflow — must be explicit if used (#332)
- Removed cluster-specific GPU constraints from model configs (now cluster-agnostic) (#327)
- Refactored README: extracted PREREQUISITES.md and WORKFLOW_GUIDE.md (#281)
- Removed hardcoded user paths from design-experiment skill docs (#312)
- Renamed C-ECE metric, comma-formatted sample sizes in reports
- Defaulted 1B model to gpu80 allocation
- Reduced SLURM CPU allocation to 1 per GPU for all models

### Fixed

- ECE metric handling of post-reduction float Score.value (#305)
- nvidia-smi field parsing crash with edge case GPU output (#324)
- pandas NA handling in parse_eval_metadata
- Boolean normalization bug in setup_inspect (#326)
- Recipe caching issue (#271)

### Removed

- `generate_all_plots()` and `load_experiment_logs()` (replaced by inspect-viz)
- Mermaid diagrams from ARCHITECTURE.md and README (replaced by static diagrams)
- Baseline separation from analysis reports (#297)
- Old viz_examples scripts (replaced by inspect_viz_examples.ipynb)
- CLEANUP_PLAN.md (capitalization cleanup complete)
- Scaffold reproducibility testing tools (temporary)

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
