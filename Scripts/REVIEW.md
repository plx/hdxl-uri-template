# Review instructions: `Scripts/`

These scripts are the repository's gates and measurement drivers. A gate that
silently passes is worse than no gate, so review fail-closed behavior first.
These rules add to the root `REVIEW.md`.

## What Important means here

Important: any change that lets a guard pass when it should fail. That
includes passing on zero files or zero matches, a swallowed exit status,
`|| true`, a pipeline whose failure is lost, or an unquoted expansion that
drops arguments. It also includes loosening a guard (a shorter forbidden list,
a narrower warning pattern, or changed expected counts or hashes outside a
fixture-only pull request), and a script documented as nonmutating that
modifies tracked files (`swift-format.sh lint` and every `check-*`).

## Always check

- Guards fail closed. A guard asserts that it inspected what it expected, so
  a moved path or an empty glob fails instead of passing. For example,
  `check-public-api.swift` requires exactly three generated headers.
- Each `check-*` guard has a `test-*.sh` detector that proves it rejects a
  known-bad input and accepts the real tree. A guard change keeps its detector
  meaningful, and a new guard needs a detector. Flag a detector that would
  still pass if its guard became a no-op.
- `#!/bin/sh` scripts stay POSIX: no arrays, `[[ ]]`, `local`, `pipefail`,
  `$'...'`, `source`, or `function`. Only `record-qa-03-environment.sh` and
  `test-qa-03-detectors.sh` use bash. Quote expansions, and use `LC_ALL=C` for
  byte-oriented `grep`.
- Scripts use `set -eu`, or deliberately check every status by hand where
  `set -e` would hide one, as `run-without-warnings.sh` does.
- Temporary state uses `mktemp` with a `trap` cleanup. Detectors build
  known-bad inputs in temporary copies and never leave modified files in the
  working tree.
- `run-without-warnings.sh` replays the full output and fails on
  warning-shaped text from both stdout and stderr. Narrowing its pattern or
  adding an allowlist needs a recorded decision.
- The constants in `check-pinned-fixtures.sh` match
  `Tests/HDXLURITemplateTests/Resources/README.md` and change only in a
  fixture-only pull request.
- Swift scripts, run as `xcrun swift Scripts/<name>.swift`, resolve the
  repository root deterministically and exit nonzero with a specific reason
  on stderr.
- A new gate is wired into `just test-all` and, if it is cheap enough, into
  `.github/workflows/core-ci.yml`. Flag a gate added to only one of them
  without explanation.
- Measurement drivers (`run-api-03-benchmarks.sh`, `measure-arch-02.swift`,
  `inventory-cross-module-inlining.swift`) record the exact commit and
  toolchain, and never overwrite existing evidence without an explicit
  opt-in such as `--replace`.

## Do not report

- Long prefixed variable names such as `fixture_guard_*` and
  `warning_guard_*` in POSIX scripts. They namespace globals because POSIX
  `sh` has no `local`.
- Deliberately bad inputs created inside `test-*.sh` detectors.
