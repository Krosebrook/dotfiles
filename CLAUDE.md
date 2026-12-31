# CLAUDE.md

See [AGENTS.md](AGENTS.md) for full repository rules and separation of duties.

## Quick Verification

Run before opening a draft PR (matching `.github/workflows/ci.yml`):

```bash
shellcheck install.sh
TMP_HOME="$(mktemp -d)" && HOME="${TMP_HOME}" bash ./install.sh && HOME="${TMP_HOME}" bash ./install.sh
```

## Working Rules

- Work on a branch and open **draft PRs only**; never push directly to `main`.
- PR reviewers are read/comment-only.
- Do not modify `.github/workflows/ci.yml` without explicit instruction.
- Keep `install.sh` idempotent and non-destructive.
- No hardcoded secrets or personal data, no unrequested paid API keys, $0/month baseline.
