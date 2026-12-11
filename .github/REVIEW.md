# Review instructions: `.github/`

These workflows gate merges, produce release evidence, and run Claude with
repository credentials. Treat every change as security-sensitive. These rules
add to the root `REVIEW.md`.

## What Important means here

Important:

- any supply-chain or privilege change: an unpinned action, broader
  `permissions`, credentials persisted or exposed to untrusted code, or a new
  trigger that runs with secrets on untrusted input;
- a script-injection risk;
- anything that lets a required gate pass without every lane succeeding;
- a renamed required check.

Style is Nit at most.

## Always check

- Third-party actions are pinned to a full 40-character commit SHA, with a
  trailing `# vX.Y.Z` comment that matches it, and never to a tag or branch.
  In Dependabot pull requests, check that the SHA and the comment move
  together. Flag grouping or auto-merge settings in `dependabot.yml`.
- Least privilege: top-level `permissions: {}` or `contents: read`, and a
  comment justifying any job permission beyond read. Flag new `write` scopes,
  `id-token: write` on new jobs, and `secrets: inherit`.
- `actions/checkout` keeps `persist-credentials: false`. Evidence jobs check
  out the exact validated SHA, as hardening does with `target_sha`.
- Never interpolate `${{ github.event.* }}` titles, bodies, comments, branch
  names, or `inputs.*` directly into `run:`. Pass them through `env:` and
  validate them, as the hardening `validate` job does with regular
  expressions. Flag `pull_request_target` and `workflow_run` triggers that
  check out pull request code with secrets available.
- The Claude workflows keep their checks fail-closed: collaborator
  permission, bot exclusion, fork exclusion, and credential presence. A lookup
  failure is an error, and a 404 or insufficient permission skips the job.
  `claude-code-review.yml` checks out the pull request head, so its
  `--allowed-tools` stays read-only plus the one comment command. Flag broader
  `Bash(...)` patterns, `Write` or `Edit`, and anything that runs pull request
  code.
- Any `run:` that pipes into `tee` sets `set -o pipefail`; otherwise a failing
  command reports success. Flag `continue-on-error`, `|| true`, and
  `if: always()` on steps that should gate. Artifact uploads and aggregate
  gates use `always()` correctly.
- The aggregate gates, `Required Swift 6.3 / Apple 26 gate` and `Required
  recurring hardening gate`, list every lane in `needs` and test that each
  result equals `success`. Adding a lane without wiring it into its gate, or
  renaming a gate's `name` (branch protection keys on it), is Important.
- `DEVELOPER_DIR` pins Xcode 26.6, runners are `macos-26`, and a step verifies
  Swift 6.3 (and, for the platform smoke job, the Apple 26 SDKs). Flag removal
  of these verification steps.
- The hardening workflow requires a full SHA for `target_sha`, a validated
  seed format, and at least 1,000,000 fuzz iterations for the candidate
  profile. Detector controls stay in its aggregate gate.
- Failure artifacts upload with `if-no-files-found: error` and an explicit
  retention period, and every job has `timeout-minutes`.

## Do not report

- `yamllint disable` comments and line-length formatting.
- The existing schedule times.
