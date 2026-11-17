# Release the packages

How-to guide. `Fnode.Core`, `Fnode.Json` and `Fnode.Yaml` release in lockstep: one `v*` tag packs and publishes all
three at the same version, so `Fnode.Json 0.2.0` always depends on `Fnode.Core 0.2.0`. A core-only change still
releases the adapters. The tag is what releases: CI never bumps versions or commits, it reacts to a tag.

## Before you start

- `CHANGELOG.md` has entries under `## [Unreleased]`. The release notes come from them.
- The tests pass: `dotnet test --solution Fnode.slnx -c Release`.
- `git status` is clean. `./publish.sh` passes `--allow-dirty`, so it will not stop you on a dirty tree.

## Release

1. Try it first: `./publish.sh --dry-run`. Nothing is written to disk or git.
2. Run `./publish.sh`. It is a wrapper around `scripts/publish.fsx` that supplies `Directory.Build.props` and
   `Fnode.slnx`. It runs a release build and test pass, asks for the bump (major, minor or patch), moves
   `[Unreleased]` into a dated section of `CHANGELOG.md`, bumps the one `<Version>` in `Directory.Build.props`,
   commits and tags.
3. Let it push `main` and the tag, or push them yourself. A pushed tag publishes to NuGet and a published version
   cannot be taken back.

A prerelease version (for example `0.3.0-alpha.1`) leaves `CHANGELOG.md` untouched so its entries roll into the
eventual stable release, and the GitHub Release is marked as a prerelease.

To re-run a release whose workflow failed, run `./publish.sh` with no `[Unreleased]` entries. It offers to retag the
latest commit with the current version, deleting and recreating the tag and force-pushing it if you choose to push.

## What the tag starts

- `publish-nuget.yml` checks the tag against `<Version>`, runs `scripts/pack.sh` (the one list of packages; it fails
  if any package is missing or not in `Fnode.slnx`) and pushes every nupkg to nuget.org through Trusted Publishing.
  Keep the file name: the Trusted Publishing policy on nuget.org is bound to it.
- `github-release.yml` attaches the same nupkgs to a GitHub Release.

## One-time setup (nuget.org)

Trusted Publishing replaces an API key, so there is no secret to rotate. It needs a policy on nuget.org for each
package id (owner `dburriss`, repo `fnode`, workflow `publish-nuget.yml`) and the repo secret `NUGET_USER`, which
holds the nuget.org username (the profile name, not the email address). Only the package owner can set these up.
The first publish of a brand-new package id may need a manual push.
