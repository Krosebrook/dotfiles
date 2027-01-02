# AGENTS.md

Operating instructions for coding agents and PR reviewers working in `Krosebrook/dotfiles`.

## Repository Overview

- Minimal idempotent shell/Git/editor bootstrap repo for GitHub Codespaces and Linux terminals.
- Key files: `install.sh`, `.aliases`, `.editorconfig`, `.gitconfig.shared`, `.devcontainer/`, `.github/workflows/ci.yml`.

## Build and Validation Commands

Match `.github/workflows/ci.yml` (`verify-dotfiles`):

```bash
shellcheck install.sh
TMP_HOME="$(mktemp -d)" && HOME="${TMP_HOME}" bash ./install.sh && HOME="${TMP_HOME}" bash ./install.sh
test -f "${TMP_HOME}/.gitconfig.shared"
test -f "${TMP_HOME}/.aliases"
COUNT="$(grep -Fc '.aliases' "${TMP_HOME}/.bashrc")" && test "${COUNT}" -eq 1
```

## Separation of Duties

- **Coding agents**: Work on a feature/chore branch and open **draft PRs only**. Never push directly to `main` and never merge your own PR.
- **PR reviewers**: Read-only / comment-only. Verify idempotency and non-destructive behavior without pushing commits.

## Do-Not-Touch Boundaries

- Do **not** overwrite `.github/workflows/ci.yml` without explicit instruction.
- Keep `install.sh` idempotent. It replaces `~/.aliases` and `~/.gitconfig.shared`, which this repo owns. It must never overwrite an existing `~/.editorconfig`, `.bashrc`, `.zshrc` or `~/.gitconfig`, including Codespaces commit-signing and credential helper settings.

## Security and Cost Baseline

- Zero hardcoded secrets, tokens, or personal email addresses.
- Zero unrequested paid API keys; maintain a $0/month baseline.
