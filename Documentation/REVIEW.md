# Review instructions: `Documentation/`

This tree holds decision records, audit evidence, benchmark reports, the
public API baseline, the hardening procedure, and release process documents.
Audits cite them as evidence, so accuracy and traceability matter more than
style. These rules add to the root `REVIEW.md`.

## What Important means here

Important:

- a factual claim that is false against the repository: wrong counts, SHAs,
  paths, commands, thresholds, or test names, or numbers that disagree with
  the data files they summarize;
- a claim of production suitability or stability, or text that authorizes a
  tag, GitHub Release, or publication outside the Release Checklist;
- an edit that rewrites a historical record and erases what was measured or
  decided;
- a change to the public API baseline with no matching intentional API change.

Wording, tone, and formatting are Nit at most.

## Always check

- Revisions are full 40-character SHAs. Issue references pair the stable
  backlog ID with the issue number, as in `API-07/#51`.
- Evidence and decision records are historical. A correction is additive,
  such as a new "Invalidated candidate history" entry, and keeps the original
  measured values, SHAs, dates, and verdicts. Flag edits that silently change
  past results.
- Benchmark reports match their sources in `Documentation/Benchmarks/Data/`
  and label measurements as machine-specific rather than as guarantees.
- Commands are real: the `just` recipes exist in `justfile`, the script paths
  exist, and the flags match the scripts.
- Settled decisions (API-03, API-05, API-06, API-08, API-10, ARCH-01 to
  ARCH-03, DOC-05) are cited, not reopened, unless the pull request is a new
  decision record with its rationale.
- `Documentation/API/HDXLURITemplate.public-api.json` changes only together
  with an intentional public API change in the same pull request, reflected in
  `CHANGELOG.md` and DocC.
- Release documents keep the candidate's untagged and unpublished status, and
  the rule that any change after the identity record creates a new candidate.
- No real secrets, private URIs, or undisclosed vulnerability details appear
  (`SECURITY.md`). Examples use synthetic values such as `example.com`.
- Changes to `Audits/Production-Readiness-Remediation-Index.md` stay
  consistent with the decision records it summarizes.

## Do not report

- Generated data under `Benchmarks/Data/`. Check only that it was not edited
  by hand and that it agrees with its report.
- Markdown style, line wrapping, or link formatting.
