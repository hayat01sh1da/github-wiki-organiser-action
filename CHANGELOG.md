# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.0.1] - 2027-01-02

### 1. Changed

- Bumped the pinned [`spreen-wiki`](https://github.com/hayat01sh1da/spreen-wiki) version 1.0.0 -> 2.0.0. Only its library interface has breaking changes: the commands that this action runs, and the inputs and outputs, are the same.

## [1.0.0] - 2027-01-01

The first stable release. The inputs and outputs are the same as in 0.1.2, and breaking changes come with a new major version only.

### 1. Added

- The floating tag `v1` always points at the latest 1.x release.

### 2. Changed

- Bumped the pinned [`spreen-wiki`](https://github.com/hayat01sh1da/spreen-wiki) version 0.2.2 -> 1.0.0.
- `README.md` links to the repository of the package and uses `@v1` in the examples.
- Renamed the GitHub Actions workflows to the job-first naming convention: files `<ecosystem>--<job>.yml` -> `<job>--<ecosystem>.yml` (e.g. `ci--action.yml`) and workflow names `<Ecosystem> - <Job>` -> `<Job> - <Ecosystem>` (e.g. `CI - Action`), with the README status badges updated to match.
- The daily workflow runs [`runtime-and-dependency-bump-action`](https://github.com/hayat01sh1da/runtime-and-dependency-bump-action) instead of the shell scripts under `.github/scripts/`, which are removed.

## [0.1.2] - 2026-08-06

### 1. Changed

- Bumped the interpreter provisioned by `actions/setup-python` 3.14.6 -> 3.14.7, picking up the CPython patch release of 2026-08-05 — notably the `tarfile` extraction-filter bypass (`gh-151558`) and the `html.parser` / `xml.etree.ElementTree` quadratic-parsing denial-of-service fixes (`gh-153030`, `gh-152674`).
- Bumped the pinned `spreen-wiki` version 0.2.1 -> 0.2.2, keeping the pin on the current release per the per-release pinning policy.
  The packaged `wiki-organise` behaviour is unchanged, so consumer runs differ only in the interpreter.
- `README.md` pins `@v0.1.2` in the usage example and the versioning-policy note; both still referenced `@v0.1.0` after the 0.1.1 release.

## [0.1.1] - 2026-07-31

### 1. Fixed

- `README.md` described the action as running the `spreen` CLI.  
  The executable was renamed to `wiki-organise` in `spreen-wiki` 0.3.0 (RubyGem) / 0.2.0 (PyPI), and `action.yml` has invoked the new name since the pin moved to 0.2.0 — only the prose was left behind, documenting a command that no longer exists.

### 2. Changed

- Bumped the pinned `spreen-wiki` version 0.2.0 → 0.2.1, picking up the fix for `wiki-organise --version` reporting `0.1.0`.  
  The action does not invoke `--version`, so runtime behaviour is unchanged; the bump keeps the pin on the current release per the per-release pinning policy.

## [0.1.0] - 2026-07-15

### 1. Added

- Initial composite action **Spreen Wiki Organiser**: checks out the caller's wiki (`wiki-repository`, defaulting to the calling repository's own wiki), installs the pinned [`spreen-wiki`](https://pypi.org/project/spreen-wiki/) PyPI package (0.1.0), and runs the `spreen` CLI (`update` / `count-report` / `llm-export` selected via `command`).
- Inputs mirroring the CLI flags (`group-by`, `language`, `home-overflow`, `template-dir`, `output`) plus action-side controls (`token`, `push`, `commit-message`, `slack-webhook-url`).
- Commit-and-push of wiki changes as `github-actions[bot]` when the run produced a diff, exposed via the `changed` output; optional Slack Incoming Webhook notification on pushed changes.
- `README.md` with usage, inputs/outputs, token & permissions guidance, and versioning policy; MIT `LICENSE.txt`.
