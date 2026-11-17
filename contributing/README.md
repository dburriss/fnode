# Contributing

For developers working in this repo. The documentation for people using the packages is in [`../docs`](../docs).
Rules for coding agents are in [`../AGENTS.md`](../AGENTS.md) (also read by `CLAUDE.md`).

## Build and test

```bash
dotnet build Fnode.slnx -c Release       # expect 0 warnings; warnings are errors
dotnet test Fnode.slnx -c Release
scripts/fable-test.sh all                # the tests under Fable JS and Python (slow)
```

The .NET SDK is 10; the libraries target `netstandard2.0` and `net10.0`.

## Layout

```
src/Fnode.Core     the core package
src/Fnode.Json     the JSON adapter package
src/Fnode.Yaml     the YAML adapter package
tests/Fnode.Tests  unit and property tests (xUnit, FsCheck)
tests/Fnode.Fable  the same tests under Fable JS and Python
docs/              documentation for package users
contributing/      this folder
```

## Documents

| I want to... | Go to |
| --- | --- |
| See where the project stands and what is next | [Status](status.md) |
| Understand how the pieces fit and the rules they follow (read before adding a feature) | [Architecture](architecture.md) |
| Know why a larger choice was made, and what was rejected | [Decisions](decisions.md) |
| Run or extend the tests under Fable | [Fable in this repo](fable-tests.md) |
| Cut a release | [Release the packages](releasing.md) |
| Read what the Fergi spike found about the API | [API findings](api-findings.md) |

The [changelog](../CHANGELOG.md) stays at the repo root because the release script updates it.
