# Release Process

Steps for creating a new cruijff_kit release. The `/check-release` skill walks through this interactively.

## Checklist

1. On `main` with a clean working tree and `git pull` current
2. Review all open PRs — merge, defer, or close each before proceeding
3. CI tests passing
4. KNOWN_ISSUES.md current
5. Update CHANGELOG.md and version in `pyproject.toml`
6. Commit changelog + version bump
7. Create annotated tag: `git tag -a v<VERSION> -m "v<VERSION>"`
8. Push `main` and tag
9. Create GitHub Release with changelog as release notes

## Changelog Categories

Within each top-level section (Added, Changed, Fixed, etc.), group entries under these sub-headings:

- **Skills & Workflows**
- **Evaluation & Metrics**
- **Observability & Testing**
- **Documentation & Data**

Omit any sub-heading that has no entries for a given release.
