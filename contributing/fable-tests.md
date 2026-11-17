# Fable in this repo

How-to and explanation for contributors: the portability rule, running the test suite under Fable, and how the
harness works. For using Fnode from a Fable project, see [`docs/fable.md`](../docs/fable.md); for where the
targets differ, see [`docs/fable-notes.md`](../docs/fable-notes.md).

## Portability rule

Where a BCL call behaves differently under Fable the code uses `#if FABLE_COMPILER` / `#if FABLE_COMPILER_PYTHON`
branches. On .NET every branch is the call the code always made, so .NET behaviour is unchanged. Fable's
`Double.TryParse` / `Int64.TryParse` ignore `NumberStyles` and culture; `String.CompareOrdinal` with offsets does
not honour them, so use `Substring` equality instead; `Double.ToString("R")` is not available.

## Run the test suite under Fable

```bash
scripts/fable-test.sh          # JS and Python
scripts/fable-test.sh js
scripts/fable-test.sh python
```

The script exits non-zero when any test fails or the run crashes (CI friendly).

Prerequisites:

- .NET SDK 8+ (the Fable tool is pinned to 5.21.0 in `.config/dotnet-tools.json`; the script runs `dotnet tool restore`)
- JS: `bun` or `node` (anything that runs ES modules). Tested with bun 1.4
- Python: 3.12+ (3.13 tested). The script creates `tests/Fnode.Fable/.venv` and installs `fable-library==5.21.0` (network needed the first time)

## Add a test file

Add the file to `tests/Fnode.Tests`, then add the same `<Compile Include=...>` line to
`tests/Fnode.Fable/Fnode.Fable.fsproj`. The Fable runner is generated from the listed files.

## How the test harness works

xUnit and FsCheck cannot run under Fable, so `tests/Fnode.Fable` compiles the **same test files** as
`tests/Fnode.Tests` through two small shims, `XunitShim.fs` and `FsCheckShim.fs`. `scripts/fable-gen-runner.fsx`
(run by the script; `dotnet fsi`) reads those files and generates `Runner.generated.fs`: one entry per `[<Fact>]`,
`[<Theory>]` data set or `[<Property>]`, calling the test function directly. Generated files are git-ignored.
`tests/Fnode.Fable` is not in `Fnode.slnx`; the harness is also runnable on .NET
(`dotnet run --project tests/Fnode.Fable`) as a check on the shims.

**FsCheck is replaced by a shim**: a seeded xorshift generator (same sequence on every target and run, no
shrinking), with `Gen.*`, `Arb.generate` for `int`, `int64`, `bool`, `string`, `float`, `NormalFloat`,
`NonNull<string>`, and `[<Property(Arbitrary, MaxTest)>]`. Generated data differs from real FsCheck's, so the .NET
and Fable runs explore different cases. `Check.maxCases` caps cases per property.

## Gotcha: do not put a generated project in a folder called `fable`

The harness references `src/Fnode.Core` by project. If that project has a folder named `fable` holding an `.fsproj`
(for example under `obj/Release/`), Fable takes the reference for an already packed Fable package and fails with
"Files in libraries ... must begin with a namespace or module declaration". `build/Fable.targets` generates the
project that ships under `fable/` in the package, so it writes it to `obj/<config>/pack-fable-project/` instead.

## Results

Last verified 2026-11-17 (Fable 5.21.0): `dotnet test` passes 159 tests; `scripts/fable-test.sh all` passes 142
entries on Fable JS and on Fable Python. The counts differ because the runner has one entry per test function and
data set, while xUnit counts each theory case. [`status.md`](status.md) holds the current numbers.
