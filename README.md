# ci-actions

Shared GitHub Actions steps for Alex's repos, so the repo-conventions checks have one definition. It is not a general-purpose action library.

## Contents

- `gitleaks/`: composite action. Installs the pinned gitleaks release, checks its checksum, and scans the full history with findings redacted. `install.sh` also works on a laptop.
- `pins/lint/`: pinned actionlint and ShellCheck for this repo's own CI.
- `gitleaks/USE_CASES.md`: what the gitleaks action must keep doing; `docs/use-cases.md`: what holds across the repo (secrets).

## Use

Call it as a step inside a job you already have, so it adds no billed job:

```yaml
- uses: actions/checkout@<sha> # v7.0.1
  with:
    fetch-depth: 0   # the scan needs the whole history
- uses: AlexHeavens/ci-actions/gitleaks@<full-commit-sha> # vX
```

Pin the action by full commit SHA. Dependabot proposes bumps.

## Setup and tests

```
gitleaks/install.sh                 # the pre-commit hook needs gitleaks
git config core.hooksPath .githooks
```

CI (`.github/workflows/ci.yml`) runs the action on this repo, then actionlint and ShellCheck.
