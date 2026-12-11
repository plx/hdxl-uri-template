# Review instructions: `Sources/`

`Sources/HDXLURITemplate` is the only shipped library target. These rules add
to the root `REVIEW.md`. This file sits at `Sources/` rather than inside the
target or its `.docc` catalog so that SwiftPM and DocC ignore it.

## Always check

### Untrusted input never traps

- Every path reachable from `URITemplate(parsing:)`,
  `evaluateAsString(parameters:)`, `evaluate(parameters:)`, template
  decoding, and the `URIVariableValue` factories rejects bad input by throwing
  the documented error. Rejecting it with `precondition`, `fatalError`,
  assertion-only validation, `!`, `try!`, out-of-range indexing, or unchecked
  integer overflow is Important.
- Use `infalliblyUnwrap(_:explanation:)` only for values that are non-`nil`
  by construction, with an explanation that names the specific invariant.
  Flag it, or a bare `!`, on anything derived from caller input. For a real
  invariant, prefer it to a bare `!`.
- `pedanticAssert` and its siblings exist only under `HEAVY_DEBUG`. They are
  extra invariant checks, never input validation. Their conditions must have
  no side effects, and results must not differ between Debug, Release, and
  `HEAVY_DEBUG`.

### Linear-time parsing and expansion

Recurring hardening measures scaling only weekly and for candidates, so the
pull request is the cheapest place to catch a regression. Flag as Important
any work that becomes superlinear in template length, value length, or
collection size, for example:

- `String.count`, `index(_:offsetBy:)`, or `distance(from:to:)` inside a
  loop over the same string;
- rescanning from the start of the input on each iteration;
- repeated string concatenation in nested loops where one reserved buffer
  would do;
- an `NSRegularExpression` built per call (validators are `static let`), or a
  pattern with nested or ambiguous quantifiers that can backtrack on
  near-miss input.

Work on `utf8` or `unicodeScalars` views as the existing code does.
Iterating `Character` (grapheme clusters) is both slower and wrong for RFC
code-point semantics.

### RFC semantics

- Per-operator allowed sets live in `Detail/ValueExpansion/`. A change to the
  characters an operator encodes or passes through needs tests that cite
  RFC 6570 section 3.2 or a pinned fixture case.
- Only `+` and `#` preserve existing `%XX` triplets. Malformed `%` sequences
  are encoded, never passed through.
- Prefix truncation counts Unicode scalars and never splits a UTF-8 sequence
  or a percent-encoded triplet.
- Parsing stays strict: flag changes that start accepting input the grammar
  rejects (unbalanced braces, invalid variable names, prefix lengths outside
  1 to 9999, a prefix combined with explode) without an RFC citation.

### Error privacy and error contracts

- Default diagnostics stay bounded and payload-free. `description`,
  `debugDescription`, `errorDescription`, `failureReason`,
  `recoverySuggestion`, `localizedDescription`, and bridged `NSError`
  `userInfo` must not interpolate template source, variable names, values,
  rendered output, or an underlying error's text. Internal error types conform
  to `RedactedDiagnosticError`, and new ones must too. A leak is Important.
- Payload lives only in explicit recovery properties (`template`,
  `parameters`, `underlyingError`, `failingVariableName`) whose documentation
  warns that the data can be sensitive.
- `ParseError.Kind` and `EvaluationError.Kind` are stable public categories.
  Adding, removing, renaming, or remapping a case, or changing a raw value or
  `description`, is a public contract change that needs DocC, `CHANGELOG.md`,
  and alignment with the API-05 decision. Reporting `.other` where a specific
  kind applies is a bug.
- `ParseError.sourceRange` is a half-open range of UTF-8 byte offsets within
  `0...template.utf8.count`, and a zero-length range is an insertion point.
  Flag offsets computed in `Character`, UTF-16, or scalar units, and ranges
  that can exceed the source.
- Throwing boundaries follow ARCH-03. Text, list, and association escaping and
  formatting are total and nonthrowing. The only value-expansion failure is a
  prefix modifier on a composite value, carried by typed
  `throws(URIVariableValue.ExpansionError)` up to the public boundary.
  `invalidURL` stays a separate failure after expansion. Flag new untyped
  `throws` below the public boundary, new unreachable error cases, and
  controlled failures replaced by traps.

### Immutable storage and concurrency

`Scripts/check-immutable-template-storage.swift` and
`Scripts/check-cross-module-inlining.swift` run in `just test-all` but not in
Core CI, so review is the only gate on a pull request.

- `URITemplateStorage` in `Detail/Template/URITemplateStorage.swift` stays an
  `internal final class` whose only stored properties are the `let`s
  `components`, `templateSource`, and `variableNames`, all set in `init`, with
  compiler-checked `Sendable`. Flag `var`, lazy or cached properties, locks,
  `isKnownUniquelyReferenced` or other copy-on-write machinery, global caches,
  and `@unchecked Sendable`. Each is Important.
- Any `@inlinable`, `@usableFromInline`, `@inline(__always)`, or
  `@_alwaysEmitIntoClient` in `Sources/` is Important. An exception needs a
  measured consumer workload and a decision record.
- Anywhere in the library, flag `@unchecked Sendable`, `nonisolated(unsafe)`,
  mutable globals or `static var`, and unsafe pointer APIs.

### Public surface and value model

- `URITemplate`, `URIVariableValue`, and `URIVariableValueType` stay
  `Sendable`, `Equatable`, and `Hashable`. They must not regain public
  `Comparable`, and the two value types must not regain `Codable`.
  `URIVariableValueType` raw values are public contract.
- `URITemplate` encodes exactly one string, its validated source, and decodes
  by reparsing through `init(parsing:)`. Decoding must not bypass validation,
  accept a structured payload, or drop the `ParseError` cause from
  `DecodingError.dataCorrupted`.
- Associations keep insertion order and unique keys. The sequence factory
  throws `AssociationError.duplicateKey(firstIndex:duplicateIndex:)`. The
  dictionary factory is nonthrowing and deterministic for any comparator,
  because ties fall back to `<`.
- The payload accessors (`textValue`, `listValue`, `associationValue`) return
  independent copies, return `nil` on a flavor mismatch, and return non-`nil`
  empty values for empty payloads.
- Check that new public declarations have accurate DocC: abstract,
  parameters, returns, throws, and privacy warnings where they apply. CI
  checks that the docs exist, not that they are right.

## Do not report

- The `// MARK:` banner style and file layout conventions.
- Internal `Comparable` conformances on detail types. Only the public ones
  were removed.
