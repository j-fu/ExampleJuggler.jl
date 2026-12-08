# Known issues / code review findings

Findings from a code review on 2026-12-08. Severity-ordered: confirmed runtime bugs first,
then logic/robustness issues found by inspection, then minor/style issues.

## Minor / style

### 9. `verbose!` and `startroot!` are oddly coupled, with no reset

`src/common.jl:10-14,29-37`

`verbose!(v)` always also calls `startroot!(pwd())`, and `startroot!` is "first call wins"
(`if startroot == ""`) with no way to reset it short of restarting Julia. In a long-lived
session (e.g. a Revise-based dev session, which is how this repo recommends working), calling
`@docmodules`/`cleanexamples` etc. for two different projects in the same session will
silently keep using the first session's root.
