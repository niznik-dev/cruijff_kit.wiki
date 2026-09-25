# CI and Nightly Workflows

> **📦 Archived — September 2026.** The setup below is described as it ran while the project was
> active. As of the archive:
>
> - All four scheduled workflows (Nightly Tests, GPU Smoke Test, Nightly Torchtune, Nightly Inspect)
>   have their cron set to `0 6 29 2 *` — they fire on leap days only, which is to say never in practice.
> - The self-hosted `della-cruijff-gpu` runner has been decommissioned, so the three GPU workflows
>   cannot run at all, even on manual dispatch.
> - The README coverage badge is frozen at 89%.
> - Dependabot's `open-pull-requests-limit` is 0, so no more dependency-update PRs.
> - PR Tests still gates any pull request that is opened, but PRs will not be actioned.

## Overview

cruijff_kit uses GitHub Actions for continuous integration and nightly health checks. Workflows fall into three categories: PR gates, post-merge reporting, and nightly canaries.

All third-party actions are pinned to specific versions. The only non-GitHub action is `schneegans/dynamic-badges-action@v1.7.0` (coverage badge).

## Workflows

### PR Tests (`pr-tests.yml`)

**Trigger:** Pull request to `main`
**Runner:** `ubuntu-latest`
**Purpose:** Gate — must pass before merge

| Step | What it does |
|---|---|
| Lint | `ruff check .` and `ruff format --check .` |
| Tests | `pytest tests/ -v --cov=cruijff_kit --cov-fail-under=67` |

This is the only workflow that enforces the coverage floor (67%).

### Test Coverage (`coverage.yml`)

**Trigger:** Push to `main`, manual dispatch
**Runner:** `ubuntu-latest`
**Purpose:** Update the README coverage badge after merge

| Step | What it does |
|---|---|
| Tests | `pytest tests/ --cov=cruijff_kit --cov-report=html --cov-report=term-missing` |
| Badge | Updates gist via `schneegans/dynamic-badges-action` |
| Artifact | Uploads HTML coverage report (30-day retention) |

Does not lint or enforce a coverage floor — PR Tests already gates that.

### Nightly Tests (`nightly-tests.yml`)

**Trigger:** Cron (twice daily), manual dispatch
**Runner:** `ubuntu-latest`
**Purpose:** Catch breakage from dependency drift on `main`

| Step | What it does |
|---|---|
| Tests | `pytest tests/ -v` |
| Notify | Warning annotation on failure |

No lint or coverage — this is a pure "is main still green" canary.

### GPU Smoke Test (`gpu-smoke-test.yml`)

**Trigger:** Cron (nightly), manual dispatch
**Runner:** `self-hosted, della-cruijff-gpu`
**Purpose:** Verify CUDA, model loading, and scaffolding tools on the HPC runner

| Step | What it does |
|---|---|
| CUDA check | Asserts `torch.cuda.is_available()` |
| Model load | Loads Llama-3.2-1B-Instruct, generates tokens |
| Scaffolding | Runs `setup_finetune.py` and `setup_inspect.py` against minimal configs |

### Nightly Torchtune (`nightly-torchtune.yml`)

**Trigger:** Cron (nightly), manual dispatch
**Runner:** `self-hosted, della-cruijff-gpu`
**Purpose:** End-to-end fine-tuning smoke test

| Step | What it does |
|---|---|
| Torchtune | Scaffolds config, runs ~10 training steps, verifies checkpoint written |

### Nightly Inspect (`nightly-inspect.yml`)

**Trigger:** Cron (nightly), manual dispatch
**Runner:** `self-hosted, della-cruijff-gpu`
**Purpose:** End-to-end eval pipeline smoke test

| Step | What it does |
|---|---|
| Inspect eval | Runs 20-sample capitalization eval against Llama-3.2-1B-Instruct |

## Schedule

All cron times are UTC. EST = UTC-5, EDT = UTC-4.

| UTC | EST | EDT | Workflow | Runner |
|---|---|---|---|---|
| 6:00 | 1:00 AM | 2:00 AM | Nightly Tests (CPU) | ubuntu-latest |
| 6:30 | 1:30 AM | 2:30 AM | GPU Smoke Test | della GPU |
| 7:00 | 2:00 AM | 3:00 AM | Nightly Torchtune | della GPU |
| 7:30 | 2:30 AM | 3:30 AM | Nightly Inspect | della GPU |
| 11:00 | 6:00 AM | 7:00 AM | Nightly Tests (morning rerun) | ubuntu-latest |

GPU workflows are staggered 30 minutes apart to avoid contention on the self-hosted runner.

## What each layer catches

| Failure mode | PR Tests | Coverage | Nightly CPU | Nightly GPU |
|---|---|---|---|---|
| Lint violations | ✅ | | | |
| Unit test failures | ✅ | ✅ | ✅ | |
| Coverage regression | ✅ | | | |
| Dependency drift | | | ✅ | |
| CUDA / driver breakage | | | | ✅ |
| Model weight corruption | | | | ✅ |
| torchtune pipeline breakage | | | | ✅ |
| inspect-ai pipeline breakage | | | | ✅ |
| Scaffolding tool breakage | | | | ✅ |
