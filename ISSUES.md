# Known issues / code review findings

Findings from a code review on 2026-12-08. Severity-ordered: confirmed runtime bugs first,
then logic/robustness issues found by inspection, then minor/style issues.

## Logic/robustness issues (found by inspection)

## Minor / style

### 8. `randmod()` uniqueness is weaker than it looks

`src/scripts.jl:33`

```julia
randmod() = "mod" * string(uuid1())[1:8]
```

This takes only the time-low field of a v1 UUID, which is a slowly-incrementing counter
(wraps every ~7 minutes), not random entropy. Fine in practice for sequential test runs, but
not the "random" guarantee the docstring implies.

### 9. `verbose!` and `startroot!` are oddly coupled, with no reset

`src/common.jl:10-14,29-37`

`verbose!(v)` always also calls `startroot!(pwd())`, and `startroot!` is "first call wins"
(`if startroot == ""`) with no way to reset it short of restarting Julia. In a long-lived
session (e.g. a Revise-based dev session, which is how this repo recommends working), calling
`@docmodules`/`cleanexamples` etc. for two different projects in the same session will
silently keep using the first session's root.
