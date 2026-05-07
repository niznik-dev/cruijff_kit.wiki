# Milestone 0.3

Checklist for the next cruijff_kit release (renamed from "Beta Readiness" on 2026-05-01 — a redirect stub remains at the old path so historical links keep working).

**Target date:** 2026-05-25 ([Beta Release milestone](https://github.com/niznik-dev/cruijff_kit/milestone/5))

**Current status:** ✅ **v0.3.0 shipped on 2026-05-07** — [release notes](https://github.com/niznik-dev/cruijff_kit/releases/tag/v0.3.0). Headline breaking changes: folder reorganization (#441), `calibration` → `logprobs` capability switch (#463), and `blueprints/model_organism/` → `blueprints/model_organisms/` rename + terminology cleanup (#462). Items below the line that didn't ship were unmilestoned and will revisit in a later milestone.

## Guiding Questions

1. **What commitments are we making to the user?**
   - `experiment_summary.yaml` is *scientifically* reproducible (same design intent), but not *deterministically* reproducible (byte-identical outputs)
   - We are *not* committing to technical enforcement of sensitive data protection (data tiers rely on Claude following instructions)

2. **How have we tested and verified those commitments?**
   - Each skill should have clear, checkable output — see "Skill checkpoints" below

## Beta Checklist

Items from the 3/13 group discussion, organized by category.

### New Capabilities

| # | Item | Description | Issue | Status |
|---|------|-------------|-------|--------|
| 1 | Tabular-to-book skill | Skill that converts tabular data to "book" (prose) format for LLM consumption | [#369](https://github.com/niznik-dev/cruijff_kit/issues/369) | Done (shipped as `convert-tabular-to-text` skill) |
| 2 | Blog post with repeatable experiment | A blog post with a "chocolate bar guarantee" that walks through a complete cruijff_kit experiment readers can reproduce | [#370](https://github.com/niznik-dev/cruijff_kit/issues/370) | Parked (majority classification follow-ups deferred until toolkit dev calms) |

### Quality & Testing

| # | Item | Description | Issue | Status |
|---|------|-------------|-------|--------|
| 3 | Skill output checkpoints | Define clear, verifiable output expectations for each skill so the workflow can be tested in stages rather than only end-to-end | [#374](https://github.com/niznik-dev/cruijff_kit/issues/374) | Done ([PR #377](https://github.com/niznik-dev/cruijff_kit/pull/377)) |
| 4 | Restructure `workflows/` directory in run-experiment | Decide between deleting `.claude/skills/run-experiment/workflows/` (the modular `optimizers/torchtune/` and `evaluators/inspect/` files supersede it) or keeping thin wrapper summaries | [#321](https://github.com/niznik-dev/cruijff_kit/issues/321) | Done ([PR #468](https://github.com/niznik-dev/cruijff_kit/pull/468), shipped in v0.3.0) |
| 5 | One simplification pass per skill | Go through each skill and remove at least one piece of unnecessary complexity (lowest hanging fruit) | [#371](https://github.com/niznik-dev/cruijff_kit/issues/371) | Deferred — unmilestoned for future cycle |
| 6 | Daily workflow test runs with tracking log | End-of-day practice: run a workflow test variant and log the result in a structured file; lightweight regression detection until a self-hosted CI runner exists | [#363](https://github.com/niznik-dev/cruijff_kit/issues/363) | Deferred — unmilestoned for future cycle |
| 7 | Expand workflow tests with task-specific tiers | Add an ACS Income tier (`workflow_test_acs_income.yaml`) to complement the three capitalization-only specs, so the workflow is validated against a real-world task type | [#362](https://github.com/niznik-dev/cruijff_kit/issues/362) | Deferred — unmilestoned for future cycle |
| 12 | Seed plumbing to torchtune configs | Pipe `seed` from `experiment_summary.yaml` through `setup_finetune.py` into generated `finetune.yaml` so per-run seeds actually take effect | [#417](https://github.com/niznik-dev/cruijff_kit/issues/417) | Done ([PR #427](https://github.com/niznik-dev/cruijff_kit/pull/427), shipped in v0.2.2) |

### Cleanup

| # | Item | Description | Issue | Status |
|---|------|-------------|-------|--------|
| 8 | Refactor naming conventions | Standardize naming across the codebase (files, functions, config keys) | [#372](https://github.com/niznik-dev/cruijff_kit/issues/372) | Partial — `model_organism` → `model_organisms` blueprint rename + legacy "synthetic"/"sanity check" framing dropped in v0.3.0 ([PR #462](https://github.com/niznik-dev/cruijff_kit/pull/462)). Broader audit deferred — unmilestoned |
| 9 | Remove orphaned files | Find and remove any leftover files that are no longer referenced or needed | [#373](https://github.com/niznik-dev/cruijff_kit/issues/373) | Done ([PR #397](https://github.com/niznik-dev/cruijff_kit/pull/397)) |
| 10 | Contributors & acknowledgments in README | Add sections recognizing code contributors and people who provided helpful conversations | [#375](https://github.com/niznik-dev/cruijff_kit/issues/375) | Done ([PR #376](https://github.com/niznik-dev/cruijff_kit/pull/376)) |
| 11 | Folder reorganization | Introduce `projects/` as home for new research work. Clean break — no migration of legacy `experiments/`/`sanity_checks/`; skills target `projects/` exclusively. See [File re-org proposal](File-re‐org-proposal) for analysis. | [#437](https://github.com/niznik-dev/cruijff_kit/issues/437) | Done ([PR #441](https://github.com/niznik-dev/cruijff_kit/pull/441), shipped in v0.3.0 — final layout uses `blueprints/` rather than `projects/`) |

## Out of Scope for Beta

Explicitly *not* pursuing these:

- **vLLM integration** — not needed for current workflows
- **DSPy integration** (prompt engineering and agentic systems) — deferred
- **PyPI release** — `pip install -e .` from the repo is sufficient
- **Technical enforcement of data tier access** — relies on Claude following CLAUDE.md instructions

## Release Steps

When all checklist items are complete:

1. Version bump in `pyproject.toml`
2. CHANGELOG entry
3. Tag and release per [Release Process](Release-Process)

> v0.3.0 stays on the `alpha` track. Graduating to `beta` (README badge, CLAUDE.md project status) is a separate decision deferred beyond this milestone.
