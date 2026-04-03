# Release Process

Steps for creating a new cruijff_kit release. The `/check-release` skill walks through this interactively.

## Checklist

1. On `main` with a clean working tree and `git pull` current
2. Review all open PRs — merge, defer, or close each before proceeding
3. CI tests passing
4. KNOWN_ISSUES.md current
5. Create a release branch (e.g., `release-0.2.1`)
6. Update CHANGELOG.md and version in `pyproject.toml`
7. Commit changelog + version bump, push branch, open PR
8. Merge the PR (use **merge commit**, not squash or rebase)
9. Pull the merge commit: `git checkout main && git pull`
10. Create annotated tag on the merge commit: `git tag -a v<VERSION> -m "v<VERSION>"`
11. Push tag: `git push origin v<VERSION>`
12. Create GitHub Release with changelog as release notes

## Versioning

cruijff_kit uses `MAJOR.MINOR.PATCH` versioning, loosely inspired by [semver](https://semver.org/) but adapted for a pre-1.0 research project:

| Level | When to bump | Examples |
|-------|-------------|----------|
| **PATCH** | Default for all releases. New skills, bug fixes, docs, CI improvements, refactors — anything that doesn't break existing workflows. | 0.2.0 → 0.2.1 |
| **MINOR** | Significant milestones worth announcing — major new capabilities, architectural shifts, or changes that would warrant a blog post or email to collaborators. | 0.2.x → 0.3.0 |
| **MAJOR** | Breaking changes to user-facing interfaces (config formats, CLI arguments, Python API). Not expected before 1.0. | 0.x → 1.0.0 |

The default is always a **patch** bump. When in doubt, it's a patch.

## Tags

Tag messages should be minimal — just `"vX.Y.Z"`. All release notes go on the GitHub Release page, which is the canonical place for release documentation. This avoids maintaining notes in two places.

## GitHub Releases

Every tagged version gets a GitHub Release. The release notes should match the corresponding CHANGELOG.md entry.

## Tag ordering

Tag **after** merging so the tag points at the merge commit on `main`. This is consistent with all past releases. Do not tag before merging — if branch protection requires a PR, the tag will end up on a non-main commit.

## Changelog Categories

Top-level sections follow [Keep a Changelog](https://keepachangelog.com/) (Added, Changed, Fixed, Deprecated, Removed). The **Added** section uses domain sub-headings; Changed, Fixed, and other sections are flat lists.

Sub-headings for Added:

- **Skills & Workflows**
- **Evaluation & Metrics**
- **Observability & Testing**
- **Documentation & Data**

Omit any sub-heading that has no entries for a given release.
