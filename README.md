# dotfiles

[![verify-dotfiles](https://github.com/Krosebrook/dotfiles/actions/workflows/ci.yml/badge.svg)](https://github.com/Krosebrook/dotfiles/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-026BD2)](LICENSE)

Personal terminal and editor defaults that load automatically whenever Kyle opens a fresh cloud workspace (GitHub Codespaces) or Linux terminal.

## Who this is for

This is a small developer setup repo. If you are looking for everyday AI guides or starter packs, head to [krosebrook.github.io](https://krosebrook.github.io/) instead.

## Is this safe and up to date?

- Zero secrets or personal data: contains no passwords, tokens, or personal email addresses. Security disclosure guidelines live in [SECURITY.md](SECURITY.md).
- Non-destructive: adds shared shortcuts without overwriting existing Git commit-signing or login settings.
- Verified in December 2026: checked automatically by `verify-dotfiles` CI (`shellcheck install.sh` plus isolated double-run idempotency test) on every push.

## Under the hood (for developers)

### What `install.sh` configures

1. Appends `[include]` for `~/.gitconfig.shared` into `~/.gitconfig` without overwriting Codespaces GPG commit-signing or credential helper settings.
2. Sources `~/.aliases` from `~/.bashrc` and `~/.zshrc` idempotently.
3. Configures `~/.editorconfig` defaults (`utf-8`, `lf`, 2-space YAML/JSON/TS/JS indentation, 4-space Python indentation).

### Local verification

```bash
shellcheck install.sh
TMP_HOME="$(mktemp -d)" && HOME="${TMP_HOME}" bash ./install.sh && HOME="${TMP_HOME}" bash ./install.sh
```

### Activate in GitHub Codespaces

Open `https://github.com/settings/codespaces`, check `Automatically install dotfiles`, and select `Krosebrook/dotfiles`.
