# Review instructions: `Benchmarks/`

The `API03`, `ARCH01`, and `ARCH02` executables produced the measurements
behind recorded decisions in `Documentation/Benchmarks/` and
`Documentation/Decisions/`. They are research harnesses, not shipped
products. These rules add to the root `REVIEW.md`.

## What Important means here

Important only for:

- a bug that makes a measurement invalid: work the optimizer can remove,
  missing warmup, setup inside the timed region, a digest that is not stable
  across processes, or different workloads compared across before and after
  revisions;
- a change that silently alters a protocol an existing report cites;
- anything that exposes harness code through the library's products.

Everything else is Nit at most. Report at most two Nits for changes here.

## Always check

- Harnesses import `HDXLURITemplate` without `@testable`, because they
  measure what a real consumer sees. Flag `@testable` and any reliance on
  `internal` or `package` symbols of the library.
- Result digests use deterministic hashing, as `StableDigest` does. Flag
  `hashValue`, `Hasher`, and `Set` or `Dictionary` iteration order in anything
  that is reported or compared across runs.
- Each timed result is consumed by a digest or accumulator, so Release
  optimization cannot remove the work. Setup such as building corpora stays
  outside the timed region unless the setup is what is measured.
- Each workload is warmed before sampling and reports the median of the
  configured sample count, measured in Release.
- If a change alters the workloads, sizes, sample counts, or method behind an
  existing report, the pull request says so. It then either regenerates the
  evidence at a recorded commit or leaves the cited report accurate. Raw data
  under `Documentation/Benchmarks/Data/` is never edited by hand.
- New harness targets stay out of `products` in `Package.swift`.
- `CompiledCachePrototype` is deliberately benchmark-only, after API-03's
  negative result. Flag any path that would expose it or wire it into the
  library.

## Do not report

- Duplication between harnesses, long files, or prototype shortcuts that do
  not affect measurement validity.
