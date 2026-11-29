# Use cases

*Drafted by Claude Code from the repo on 2026-11-29; Alex to confirm.*

What this repo must keep doing for Alex. A change that drops or breaks one needs his say-so.

| Use case | Proved by |
|---|---|
| One step in a job my repo already has scans its whole history for secrets. | The `checks` job in `.github/workflows/ci.yml` runs `./gitleaks` on this repo's history. That a planted secret fails the scan is untested. |
| The scan uses the pinned gitleaks release, checksum-verified. | `gitleaks/install.sh` checks the checksum on every `checks` run. That a wrong checksum fails is untested. |
| A finding shows where the secret is without printing it. | Untested. The action passes `--redact`. |
| `install.sh` puts the same pinned gitleaks on my Linux and Mac machines for the pre-commit hook. | The `checks` job runs it on Linux x86-64. macOS and ARM are untested. |
| No secret reaches this repo. | The `.githooks/pre-commit` gitleaks scan and the scan step in the `checks` job. |
