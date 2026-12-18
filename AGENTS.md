# AGENTS.md

Guidance for coding agents working in this repository.

## Project Overview

GitHub Action (`action-wordpress-plugin-asset-update`) that deploys WordPress.org plugin `readme.txt` and `.wordpress-org/` asset updates via Subversion (SVN) without cutting a new plugin release.

## Repository Layout

- `action.yml`: Composite GitHub Action definition
- `deploy.sh`: Bash script that checks out the WordPress.org SVN repository, syncs readme and asset changes, and commits them
- `.github/workflows/test.yml`: CI workflow running ShellCheck against shell scripts on `develop`
- `README.md`, `CHANGELOG.md`, `CONTRIBUTING.md`: Documentation and release history

## Commands

- Lint shell script: `shellcheck deploy.sh`
- Syntax check shell script: `bash -n deploy.sh`

## Conventions and Gotchas

- The default branch is `develop`; target pull requests to `develop`.
- Keep `deploy.sh` POSIX/Bash-safe and passing `shellcheck` with no warnings (`test.yml` enforces ShellCheck on pushes and PRs).
- Preserve existing environment variable contracts (`SVN_USERNAME`, `SVN_PASSWORD`, `SLUG`, `ASSETS_DIR`, `README_NAME`, `IGNORE_OTHER_FILES`) so downstream workflows do not break.
- Never log or echo `SVN_PASSWORD` or other credentials in shell output.
- Keep changes focused and minimal.
