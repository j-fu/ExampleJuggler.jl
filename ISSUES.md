# Known issues / code review findings

Findings from a code review on 2026-12-08. Severity-ordered: confirmed runtime bugs first,
then logic/robustness issues found by inspection, then minor/style issues.

## Confirmed bugs (reproduced at runtime)

### 1. `ENV["PLUTO_PROJECT"] = nothing` does not clear the variable

`ext/ExampleJugglerPlutoExt.jl:42`

```julia
ENV["PLUTO_PROJECT"] = nothing
```

`Base.EnvDict`'s `setindex!` stringifies the value, so this stores the literal string
`"nothing"` instead of deleting the key. Verified:

```julia
julia> ENV["X"] = nothing; ENV["X"]
"nothing"
```

The documented notebook idiom
(`haskey(ENV, "PLUTO_PROJECT") && Pkg.activate(ENV["PLUTO_PROJECT"])`) will therefore stay
`true` forever after the first notebook test, and will later try to `Pkg.activate("nothing")`,
silently creating/activating a bogus `nothing` environment.

**Fix:** `delete!(ENV, "PLUTO_PROJECT")`.

### 2. Dead/broken default argument in `homogenize_notebooklist`

`src/common.jl:81`

```julia
homogenize_notebooklist(list = Vector{Union{String}, Pair{String, String}}) = homogenize_entry.(list)
```

This looks like an attempted type annotation but is written as a default *value*. If ever
called with no argument it throws:

```
too many parameters for type `Array`: expected 1, got 2
```

(confirmed). Currently harmless because every call site passes an explicit list, but it is
dead/misleading code. Likely intended: `list::Vector{Union{String, Pair{String,String}}}`.

### 3. Unhygienic `mod = include(...)` in `@testmodule`/`@plotmodule`/`@plotscript` can shadow `Base.mod`

`src/modules.jl:38-52,160-170`, `src/scripts.jl:69-82`

These macros do `esc(:(mod = include($source); ...))`, assigning into the *caller's* scope
under the fixed name `mod`. Called directly at a module's top level (not inside a
function/loop), this rebinds `mod`, permanently shadowing `Base.mod` for the rest of that
scope. Reproduced:

```julia
module M
using ExampleJuggler
ExampleJuggler.@testmodule("ProbeModule.jl", a = 2)
end
M.mod(7, 3)
# ERROR: MethodError: objects of type Module are not callable
```

The plural wrappers (`@testmodules`, `@plotmodules`) happen to dodge this specific symptom
because their `for source in ...` loop body is a Julia "soft scope", so the assignment stays
loop-local instead of touching the module global. That protection is an accident of Julia's
soft-scope rules, not a deliberate design choice, and it applies by the same mechanism to the
other generic names these macros assign (`source`, `sources`, `base`, `ext`): if the calling
scope already has a global of one of those names, the loop will silently overwrite it instead
of creating a local.

**Fix:** don't rely on scope accidents — use `let`/`gensym`'d locals for internal bookkeeping
variables, and only `esc()` the user-supplied subexpressions (`$source`, `$(kwargs...)`), not
the whole template.

## Logic/robustness issues (found by inspection)

### 4. `docmodules` pushes a markdown path even when the source file is skipped

`src/modules.jl:100-116`

```julia
if ext == ".jl"
    cp(...); Literate.markdown(...)
else
    @warn "... appears to be not a Julia file, skipping"
end
push!(example_md, joinpath(x_examples, splitext(basename(example_source))[1] * ".md"))
```

The `push!` runs unconditionally, so a non-`.jl` entry still contributes a `.md` path that was
never generated; `makedocs` later gets handed a dangling reference.

**Fix:** move the `push!` inside the `if ext == ".jl"` branch.

### 5. Asymmetric/fragile Pkg environment switching across the two Pluto extensions

- `ExampleJugglerPlutoStaticHTMLExt.docplutostatichtml` saves
  `project = Base.active_project()`, activates `pluto_project`, and restores it afterward —
  but with no `try/finally`, so an exception in `build_notebooks` leaves the environment
  switched.
- `ExampleJugglerPlutoSliderServerExt.docplutosliderserver` activates `pluto_project` but
  **never restores the original active project at all**. If `pluto_project` differs from the
  docs environment (the documented use case), subsequent code in the same `make.jl` run (e.g.
  the `makedocs()` call) keeps running against the notebooks' environment.

Note this path isn't covered by `test/runtests.jl` (`PlutoSliderServer`/`PlutoStaticHTML` are
in `[extras]` but not in the `test` target of `Project.toml`), so CI doesn't catch regressions
here.

**Fix:** mirror the save/restore in `docplutosliderserver`, and wrap both restores in
`try/finally`.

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
