# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Fixed

- `testplutonotebook` restores a previously set `PLUTO_PROJECT` environment variable
  (or removes it if it was unset) instead of leaving it set to the literal string `"nothing"`
- Remove the broken default argument from `homogenize_notebooklist`, which used to error
  with `too many parameters for type Array` when called without arguments
- Keep the internal bookkeeping variables of `@plotmodule`, `@plotmodules`, `@testmodule`,
  `@plotscript` and `@plotscripts` in `let` blocks so they no longer shadow names such as
  `mod`, `sources`, `base` or `ext` in the calling module
- `docmodules` no longer returns a path to a markdown file for skipped non-Julia entries
  (and keeps titles and paths aligned for the remaining entries)
- `docplutostatichtml` and `docplutosliderserver` restore the previously active Pkg project
  in a `finally` block; `docplutosliderserver` now restores it at all (previously it left the
  notebook environment active)
- `docmodules` and `docplutonotebooks` restore the working directory in a `finally` block,
  so a failure during documentation generation no longer leaves the process in another
  directory

### Changed

- Factor the common line replacement logic of `replace_source_url` and `replace_atat` into
  a shared `replace_lines` helper
- Generate module names in `randmod()` from a full random UUIDv4 instead of the
  8-character time-low fragment of a UUIDv1

## [2.8.0] - 2026-10-11
- `invokelatest` for plot generation from scripts
- Julia >=1.10

## [2.7.0] - 2026-09-09
- Allow to pass documenter_code_blocks option to @docplutonotebooks

## [2.6.0] - 2026-07-21
- Update Pluto compat to include 1

## [2.5.1] - 2026-01-09
- Catch errors during @testplutonotebooks

## [2.5.0] - 2026-01-08
- run script tests in the directory where script is located
- runic format and other checks

## [2.4.0] - 2025-10-31
- Improve error output for script testing
- get rid of Base.get_extension

## [2.3.1] - 2025-10-22
 - use `invokelatest` in `plotmodule` to be in line with strict world age semantics from Julia 1.12 (see [Julia#58511](github.com/JuliaLang/julia/issues/58511))

## [2.3.0] - 2025-07-04

- Update notebook environments
- Improve documentation
- Runic formatting
- Allow parallel execution of notebooks in @docplutosliderserver
  - Use asyncmap and ChunkSplitters.chunks to organize this
  - Add ntasks option to @docplutonotebook (default value is Threads.@nthreads)
- Minimum Julia 1.9 
  - remove support of Requires
  
## [2.2.0] - 2025-02-12

- More invokelatest statements to satisfy 1.12
  Needed also now for accessing newly defined module, not only its functions.

## [2.1.0] - 2024-11-05

- Update to PlutoStaticHTML v7 and Pluto v0.20
- Add `append_build_context` option
- Allow PlutoSliderSever v1
- Pass append_build_context to PlutoStaticHTML

## [2.0.1] - 2024-03-09

- CI on apple silicon
- Added aqua test, undocumented docstrings test

## [2.0.0] - 2024-02-20

- Breaking: One needs to  import Pluto, PlutoStaticHTML  or PlutoSliderServer
- Move all direct and indirect dependencies on Pluto into extensions. 

## [1.0.0] - 2024-02-02

- Use distributed for static html generation from notebooks
- Add `use_module_titles` flag for @docmodules
- Set version to 1.0.0 for full SemVer
