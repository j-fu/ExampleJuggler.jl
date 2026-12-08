# Known issues / code review findings

Findings from a code review on 2026-12-08. Severity-ordered: confirmed runtime bugs first,
then logic/robustness issues found by inspection, then minor/style issues.

## Logic/robustness issues (found by inspection)

### 6. `cd(thisdir)` restoration isn't exception-safe

`docmodules` and `docplutonotebooks` (`src/modules.jl`, `src/plutoext.jl`)

Both capture `thisdir = pwd()` and `cd` back to it only at the very end of the function, not in
a `finally`. If `Literate.markdown`/`build_notebooks` throws partway through the loop, the
process's cwd is left changed for whatever runs next.

**Fix:** wrap the body in `try ... finally cd(thisdir) end`, or use `cd(dir) do ... end` where
possible (as already done in `@testscript`).

## Minor / style

### 7. DRY violation between `replace_source_url` and `replace_atat`

`src/modules.jl:1-30`

`replace_source_url` and `replace_atat` are byte-for-byte identical line-processing loops
except for the `replace(...)` pattern used:

```julia
function replace_source_url(input, source_url)
    lines_in = collect(eachline(IOBuffer(input)))
    lines_out = IOBuffer()
    for line in lines_in
        println(lines_out, replace(line, "@__SOURCE_URL__" => source_url))
    end
    return String(take!(lines_out))
end

function replace_atat(input)
    lines_in = collect(eachline(IOBuffer(input)))
    lines_out = IOBuffer()
    for line in lines_in
        println(lines_out, replace(line, "@@" => "@"))
    end
    return String(take!(lines_out))
end
```

**Fix:** factor into one helper, e.g. `replace_lines(input, pat, rep)`, per the project's own
DRY rule.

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
