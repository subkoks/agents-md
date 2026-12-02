# AGENTS.md

Project rules apply within the authorization and safety limits of the personal policy at `~/AGENTS.md`.

## Cursor Cloud specific instructions

This is a documentation/rules governance repo (no runtime services). The "application" is the set of bash scripts that validate, build, and check drift of canonical rule artifacts.

### Key commands

| Action | Command |
| --- | --- |
| Rebuild generated artifacts and run governance checks | `make governance-run` |
| Local CI mirror (lint+check+test) | `make ci` |
| Strict validation + drift | `make check` |
| Run tests (bats-core) | `make test` |
| Aggregate lint | `make lint` |
| Config security scan | `make security-scan` |
| Build artifacts | `./scripts/build-rule-artifacts.sh` |
| Build structured rules (json+tsv) | `make structured-rules` |
| Query structured rules | `make query ARGS="--severity critical"` |
| Health check (with logs) | `make health` |
| Lint shell scripts | `shellcheck -e SC1091 -e SC2155 scripts/*.sh` |
| Lint markdown | `markdownlint-cli2 "**/*.md" "#dist" "#node_modules" "#CHANGELOG.md"` |
| Lint GitHub Actions | `actionlint` |
| Run all pre-commit hooks | `pre-commit run --all-files` |

### Gotchas

- Inspect `core.hooksPath` before installing pre-commit. Preserve the existing hook path unless hook migration is in scope.
- shellcheck exclusions used by the project: `-e SC1091 -e SC2155` (see `.pre-commit-config.yaml`).
- Built artifacts go to `dist/rules/` (gitignored). Always regenerate via `scripts/build-rule-artifacts.sh` rather than editing directly.
- No language runtime dependencies (no npm/pip/cargo install needed). Only system tools: `bash`, `shellcheck`, `markdownlint-cli2`, `actionlint`, `pre-commit`, `bats` (for `make test`).
- Tests live in `tests/*.bats` and are hermetic: each builds a throwaway repo copy under `$BATS_TEST_TMPDIR` and never touches the working tree or real `$HOME`.
- `make check` includes a strict drift check that fails if `dist/rules/` artifacts are missing. Run `./scripts/build-rule-artifacts.sh` first (or use `make governance-run` which builds then checks).
- Some pre-existing pre-commit failures exist in the repo (trailing whitespace in `ideas/`, duplicate YAML key in `.github/rulesets/code-review.yml`, git executable bits on two scripts). These are not caused by agent changes.
