# Review instructions

HDXLURITemplate is a pre-release Swift 6.3 library that parses and expands
RFC 6570 URI Templates on Apple 26 platforms. Its bar is evidence-backed
correctness: settled choices are recorded under `Documentation/Decisions/`,
and every gate is expected to fail closed.

This root file holds cross-cutting rules and the rules for `Tests/`, because
Code Review ignores `REVIEW.md` files under directories named like `tests`.
Scoped files add rules for `Sources/`, `Scripts/`, `Hardening/`,
`Benchmarks/`, `Documentation/`, and `.github/`.

## What Important means here

Reserve 🔴 Important for findings that would:

- produce output that violates RFC 6570 plus verified errata, or the
  documented contract: wrong encoding, wrong operator prefix, separator, or
  named-pair behavior, wrong handling of undefined or empty values, a prefix
  miscount, or a template accepted or rejected incorrectly;
- crash, trap, hang, or scale superlinearly on caller-controlled templates or
  values (`SECURITY.md` treats these as vulnerabilities);
- leak template source, variable names, values, rendered output, or nested
  error text into a default diagnostic (`description`, `debugDescription`,
  `errorDescription`, `failureReason`, `localizedDescription`, bridged
  `NSError` user info) or into CI logs;
- change public API, `Codable` format, error kinds, error-range semantics, or
  `Sendable` guarantees without matching DocC, `CHANGELOG.md`, and (where one
  exists) decision-record updates;
- weaken a gate: skipped, disabled, or deleted tests, edited pinned fixtures,
  loosened thresholds or expected counts, `continue-on-error`, `|| true`, a
  guard that can pass vacuously, or broader workflow permissions;
- claim production suitability or stability, or authorize a tag, GitHub
  Release, or registry publication outside `Documentation/Release/Release-Checklist.md`.

A violation of any rule a scoped `REVIEW.md` marks Important is Important.
Naming, structure, comment wording, alternative idioms, and refactoring
suggestions are 🟡 Nit at most.

## Cap the nits

Report at most five Nits per review. Prefer no Nit to a speculative one.

Report 🟣 Pre-existing findings only when they are Important-class (crash,
privacy leak, RFC violation, weakened gate) or sit in code the pull request
touches.

## Require evidence

- A claim about URI-template behavior must cite an RFC 6570 section, a pinned
  fixture case, or an existing test, not an inference from a name. RFC 6570
  has many counterintuitive rules; see "Known-correct behavior" below.
- A performance claim must name the specific loop or operation and its
  complexity in terms of template, value, or collection size.
- A concurrency claim must name the shared mutable state involved.

## Do not report

- Anything Core CI already enforces: `swift-format` layout and presence of
  public-declaration docs; compiler and unhandled-resource warnings (the
  warning guard fails closed); DocC diagnostics, unresolved DocC links, and
  missing abstracts; README and DocC example drift from
  `Tests/PublicAPIConsumer`; pinned-fixture counts, bytes, and hashes; build or
  test failures in Debug, Release, and `HEAVY_DEBUG`; Apple 26 platform
  compilation.
- Requests to support Linux, other non-Apple platforms, Swift toolchains
  before 6.3, Swift language mode 5, or Apple OS versions before 26. These are
  out of scope by decision.
- Suggestions to restore settled removals: the Objective-C facade, `Codable`
  on `URIVariableValue` or `URIVariableValueType`, public `Comparable`,
  `ParseError.underlyingError`, `DataValidationError`, a compiled or AST
  template cache, or an AST persistence format (API-03, API-05, API-06,
  API-08, API-10). Flag only a pull request that reverses one of these without
  a new decision record.
- Suggestions to add `@inlinable`, `@usableFromInline`, `@inline(__always)`,
  or `@_alwaysEmitIntoClient` for speculative performance (ARCH-02).
- Suggestions to turn `URITemplate`'s storage into a struct (measured and
  rejected in ARCH-01).
- License text under `LICENSES/`, and the content of the vendored JSON
  fixtures (but always flag edits to them; see Tests).
- Code that deliberately breaks production rules to prove a detector works:
  racy, quadratic, warning-emitting, or unformatted inputs built by
  `Scripts/test-*.sh` or detector tests.

## Always check

### Every pull request

- A behavioral bug fix includes a focused regression test that fails before
  the fix and passes after it (`CONTRIBUTING.md`). A fix without one is
  Important unless the pull request explains why no test is possible.
- User-visible changes update `CHANGELOG.md` under `[Unreleased]` in the right
  Keep a Changelog category. Incompatible changes go under `Changed` or
  `Removed` with migration guidance; security-relevant changes go under
  `Security`. CI does not check this.
- Prose claims stay true: when behavior, limits, supported environments, or
  guarantees change, `README.md`, DocC articles, `SECURITY.md`, and
  `Documentation/API/README.md` change with them. CI compiles the examples but
  does not check that the surrounding prose is still accurate.
- One coherent issue per pull request: flag fixture updates, formatting
  sweeps, or generated output mixed into a behavioral change.
- `Package.swift`: the package has zero dependencies and exactly one library
  product. Flag a new dependency, product, platform change, or unsafe flag
  without explicit rationale. Benchmark and hardening targets must never be
  added to `products`.
- New public API is deliberate. Flag access widened to `public` without a
  stated API rationale, and new public API not exercised by
  `Tests/HDXLURITemplatePublicAPITests` or the `Tests/PublicAPIConsumer`
  package.
- A changed or added `REVIEW.md` sits outside SwiftPM target directories and
  the `.docc` catalog. SwiftPM warns on unhandled files in a target, and DocC
  treats every Markdown file in the catalog as an article. It must also sit
  outside directories Code Review skips (such as `tests` or `fixtures`), and
  it names paths in backticks rather than Markdown links, because a link to a
  file the pull request changes makes Code Review skip the whole file.

### Tests

- Never hand-edit the four pinned JSON files in
  `Tests/HDXLURITemplateTests/Resources/`. A fixture update is its own pull
  request that replaces all four byte-for-byte from one reviewed upstream
  commit and updates, together, the fixture README, the constants in
  `Scripts/check-pinned-fixtures.sh`, fixture-count tests,
  `THIRD_PARTY_NOTICES.md`, and `LICENSES/` when terms changed. A fixture
  change mixed with implementation changes is Important.
- Flag as Important anything that reduces conformance coverage: deleting,
  filtering, or skipping pinned cases; changing the 270-case expectation (234
  positive, 36 negative); adding `.disabled`, `withKnownIssue`, a conditional
  `.enabled(if:)`, or an early return to get a failing case past CI; or
  loosening an expected value to match new output without RFC justification.
- Project-specific interpretations and regressions belong in separate Swift
  test files, never in fixture JSON.
- `Tests/HDXLURITemplatePublicAPITests` and `Tests/PublicAPIConsumer` must not
  use `@testable import`: they are the evidence that a real consumer can use
  the API. In `Tests/HDXLURITemplateTests`, `@testable` is acceptable only
  when the test owns an internal invariant.
- Test targets use Swift Testing (`import Testing`, `@Test`, `#expect`,
  `#require`). Flag new XCTest usage.
- Tests are deterministic: no unseeded randomness and no dependence on `Set`
  or `Dictionary` iteration order or `hashValue` across runs. Timing-based
  checks follow the established stabilized pattern: warm every size, rotate
  size order across sample rounds, and compare growth ratios rather than
  absolute durations. Flag new absolute-latency assertions.
- Privacy tests check payload-free diagnostics against explicit sentinel
  inputs. They do not search diagnostic prose for arbitrary substrings of
  generated input, which produces false disclosure findings.
- Tests that assert on error metadata check the semantic `kind` and UTF-8
  `sourceRange`, not the wording of default descriptions, except in tests
  that exist to lock those descriptions.

## Known-correct behavior: do not flag

These behaviors are deliberate and pinned by the conformance suite or the
documented contract:

- Only reserved (`{+x}`) and fragment (`{#x}`) expansion pass reserved
  characters (`:/?#[]@!$&'()*+,;=`) and existing `%XX` triplets through
  unencoded. Every other operator percent-encodes everything outside the
  unreserved set, including `%` as `%25`.
- Undefined variables are omitted. If every variable in an expression is
  undefined, the operator's leading character is omitted too. Empty lists and
  empty associations are undefined, except that a prefix modifier on one still
  fails with `.prefixModifierNotApplicable` instead of being omitted.
- An empty string is defined: `{x}` expands to nothing, `{;x}` to `;x`, and
  `{?x}` to `?x=`.
- Unexploded associations join keys and values with commas (`{?keys}` gives
  `?keys=k1,v1,k2,v2`); exploded associations emit one `key=value` per entry.
- Associations are ordered. The sequence factory preserves caller order and
  throws on a duplicate key; the dictionary factory is nonthrowing and sorts
  keys ascending by default. This ordering is intentional, not
  nondeterminism.
- A prefix modifier (`:n`, 1 to 9999) counts Unicode scalars, not grapheme
  clusters, UTF-16 units, or bytes. In reserved and fragment expansion, an
  existing percent-encoded UTF-8 sequence counts as one scalar and is never
  split. A prefix modifier on a list or association throws.
- Apostrophe literals follow verified RFC erratum 6937, a deliberate
  departure from the original grammar text.
- `evaluate(parameters:)` checks only that Foundation can build a `URL`. It
  does not validate scheme, host, or destination; this is documented, not a
  missing security check.
- `URITemplate` equality and hashing compare parsed components, while
  `Codable` and `templateRepresentation` use the exact source string.
- `description` and `debugDescription` of `URITemplate` and
  `URIVariableValue` can expose source or values by documented design. Flag
  only code that routes them into error diagnostics.
