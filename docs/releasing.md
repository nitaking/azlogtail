# Releasing

This document describes how to publish a new azlogtail release. Releases use semantic version tags such as `v0.11.0`.

## 1. Prepare the release

Open a pull request, such as `release/v0.11.0`, with these changes:

- In `CHANGELOG.md`, add `## [0.11.0] - YYYY-MM-DD` below `## [Unreleased]`.
- At the end of `CHANGELOG.md`, point `[Unreleased]` at `v0.11.0...HEAD` and add a `[0.11.0]` compare link.
- In `README.md` and `README.ja.md`, update the aqua package version, such as `nitaking/azlogtail@v0.11.0`.

The release workflow takes the release notes from the `CHANGELOG.md` section for the tag. It fails if the section is missing.

Merge the pull request into `main`.

## 2. Tag the release

On `main`, at the commit that is on `origin/main`, run:

```sh
mise run release -- v0.11.0
```

The task checks that tracked files have no changes, that `HEAD` matches `origin/main`, and that the tag does not exist yet. It then runs `go test ./...`, creates an annotated tag, and pushes it.

## 3. Let the release workflow finish

Pushing the tag starts `.github/workflows/release.yml`. It runs these jobs:

| Job | What it does |
| --- | --- |
| `build` | Runs the tests, builds the archives and `checksums.txt`, and attests the archives. |
| `publish` | Creates the GitHub Release. Tags with `-` are published as prereleases. |
| `tap` | Updates the `azlogtail` and `acatail` formulas in `nitaking/homebrew-tap`. It is skipped for prereleases. |
| `verify` | Installs the release from GitHub Releases, Homebrew, aqua, and `go install`, and checks the reported version. |

The `tap` job needs the `HOMEBREW_TAP_TOKEN` repository secret. If the job fails, update the tap locally with:

```sh
mise run tap -- v0.11.0
```

Then run the **Verify install** workflow manually for the tag.

## 4. After the release

### Go module proxy

Fetch the new version through the Go module proxy, so that pkg.go.dev and deps.dev pick it up:

```sh
GOPROXY=proxy.golang.org go list -m github.com/nitaking/azlogtail@v0.11.0
```

deps.dev can take some time to show the new version.

### aqua

azlogtail is in the aqua standard registry as [`nitaking/azlogtail`](https://github.com/aquaproj/aqua-registry/blob/main/pkgs/nitaking/azlogtail/registry.yaml). The entry covers new versions without changes, as long as the release keeps the same assets:

- Archives named `azlogtail_{{.OS}}_{{.Arch}}.tar.gz`
- `azlogtail` and `bin/atail` inside each archive
- The same supported operating systems and architectures

If a release changes any of these, open a pull request to [aquaproj/aqua-registry](https://github.com/aquaproj/aqua-registry) that adds a `version_overrides` entry for the new version. aqua cannot install that version until the change is in a standard registry release, and the aqua job in **Verify install** fails until then.
