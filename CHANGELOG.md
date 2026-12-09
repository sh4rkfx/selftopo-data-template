# Changelog

Changes to the selftopo data repository template. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html). The major version matches the selftopo release line the sync workflow follows (`v1`, `v2`). Versions 1.0.0 to 2.0.0 were compiled afterwards from the Git history.

New version: add a section `## [x.y.z] – YYYY-MM-DD` at the top. After the merge to `main`, `.github/workflows/release.yml` creates the tag `vx.y.z` and a GitHub release with that section. The release workflow only runs in this template, not in repositories created from it.

Repositories created from the template do not update themselves. To take over a new version, copy `.github/workflows/sync.yml` from the template.

## [2.0.0] – 2026-11-10

### Changed
- The sync workflow follows the selftopo tag `v2` (newest 2.x release) instead of `v1`. Pin an exact tag with the repository variable `SELFTOPO_CODE_REF`.

### Added
- Source `lifestyle` for *Run workflow*.
- Optional push notification with the Today card after each sync (secret `VAPID_PRIVATE_KEY`, from `python -m selftopo push-keys`); input `push_test` sends a test notification. A failed notification never fails the run.

## [1.1.0] – 2026-11-01

### Changed
- The sync workflow follows the selftopo release tag `v1` and falls back to `main` if the tag does not exist. The README explains the versions.

## [1.0.0] – 2026-11-01

### Added
- Template for the private selftopo data repository: daily sync workflow for Garmin, Hevy and YAZIO, README and `.gitignore`.
