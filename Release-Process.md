# Release Process

Steps for creating a new cruijff_kit release.

## Pre-release

1. All PRs merged to main
2. CI tests passing
3. CHANGELOG.md updated (move items from [Unreleased] to new version)
4. KNOWN_ISSUES.md current
5. Update version in `pyproject.toml` to release version

## Create release

1. Create and push tag:
   ```bash
   git tag -a v0.1.0 -m "Alpha release"
   git push origin v0.1.0
   ```

2. (Optional) Create GitHub Release from the tag with release notes
