# Review instructions: `Hardening/`

`Hardening/QA03` is the recurring hardening runner: deterministic fuzzing,
shared-template concurrency stress, and Release scaling checks. Its output is
release-candidate evidence, and its procedure is
`Documentation/Hardening/QA-03-Recurring-Hardening.md`. It is not a shipped
product. These rules add to the root `REVIEW.md`.

## What Important means here

Important: anything that makes the evidence weaker or nonreproducible, or
lets the runner pass while the library regresses. Report Nits here only when
they clearly help.

## Always check

- `QA03/baselines.json` is frozen evidence input: the thresholds
  (`maximumAdjacentRatio` 3.0, `maximumFittedExponent` 1.25), workloads,
  sizes, and repetitions. A change is Important unless the pull request
  explains it, updates the QA-03 document, and records which evidence it
  invalidates. Loosening a value to get a green run is never acceptable.
- All generated cases derive from `QA03DeterministicGenerator` seeded by the
  root seed, and each case seed depends only on the root seed and index, so
  `--replay-index` reproduces one case exactly. Flag
  `SystemRandomNumberGenerator`, `.random`, clock-derived seeds, and
  `hashValue`, `Hasher`, or `Set` and `Dictionary` iteration order feeding
  generation, digests, or reported results. Swift hashing is randomly seeded
  per process.
- Changing the order or number of generator draws silently changes every
  later case and invalidates recorded seeds and digests. Flag it unless the
  pull request says so and updates the QA-03 document. Failures must keep
  reporting `seed`, `index`, and `case-seed`.
- The privacy oracle checks diagnostics against explicit, component-local
  `SENSITIVE_TEMPLATE_` and `SENSITIVE_VALUE_` sentinels, every 1,000th index
  and on every replay. Flag a return to matching arbitrary generated source as
  substrings of diagnostic prose, and flag sentinels removed from any
  error-bearing component: parse, evaluation, or URL.
- Scaling measurement warms every size, rotates size order across sample
  rounds, and measures process CPU time instead of wall-clock time. Flag a
  reversal of any of these, and any comparison of absolute latencies.
- Concurrency phases share one template across one-worker tasks, core-count
  tasks, and dispatch threads, and compare against a deterministic digest.
  Flag changes that give workers independent copies, which no longer test
  shared reads, or that skip result comparison.
- The workflow redirects stdout to the JSON report and stderr to progress and
  resource logs. Flag a new `print` to stdout in a report-producing mode, and
  any failure path that exits zero.
- `Scripts/test-qa-03-detectors.sh` must still prove that seed replay, the
  scaling analyzer, and Thread Sanitizer catch known failures.
- Support code keeps `package` access. It must not become `public` or join
  `products` in `Package.swift`.
- Changes to the analyzer (`Scaling.swift`) or generator logic update
  `Tests/HDXLURITemplateTests/Hardening/QA03HardeningSupportTests.swift`.
