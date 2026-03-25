# Release Process

Steps for creating a new cruijff_kit release. The `/check-release` skill walks through this interactively.

## Checklist

1. All PRs merged to main
2. CI tests passing
3. CHANGELOG.md updated (move items from [Unreleased] to new version)
4. KNOWN_ISSUES.md current
5. Update version in `pyproject.toml`
6. Commit changelog + version bump
7. Create annotated tag: `git tag -a v<VERSION> -m "v<VERSION>"`
8. Push commit and tag
9. Create GitHub Release with changelog as release notes

## Changelog Categories

Within each top-level section (Added, Changed, Fixed, etc.), group entries under these sub-headings:

- **Skills & Workflows**
- **Evaluation & Metrics**
- **Observability & Testing**
- **Documentation & Data**

Omit any sub-heading that has no entries for a given release.
