# ci-actions

- Run: none; the actions run in CI. Local check: `gitleaks/install.sh` then `gitleaks git --redact --no-banner`.
- Test: the `CI` workflow runs the action against this repo, plus actionlint and ShellCheck.
- Docs: `README.md`, `gitleaks/USE_CASES.md` for what the gitleaks action must keep doing, `docs/use-cases.md` for what holds across the repo.
- Before each commit, check the staged diff for secrets. The pre-commit hook needs `git config core.hooksPath .githooks`.
- This repo is public, because other repos call it. Put no secret, internal URL or company detail in it.
