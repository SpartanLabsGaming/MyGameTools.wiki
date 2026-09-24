# Release and Versioning

The release process is defined in
[CONTRIBUTING.md](https://github.com/SpartanLabsGaming/MyGameTools/blob/master/CONTRIBUTING.md)
and the full release history lives in
[CHANGELOG.md](https://github.com/SpartanLabsGaming/MyGameTools/blob/master/CHANGELOG.md).

## Version format

GameTools uses `Major.Feature.MinorChange`, optionally with a trailing bug-fix letter:

```text
5.2.0
5.2.1
5.2.0a
6.0.0
```

| Change | Version action |
| --- | --- |
| `feat` | Increment Feature |
| `fix` or `perf` | Increment MinorChange, or use a trailing letter |
| Breaking `feat!` / `BREAKING CHANGE` | Increment Major |
| Docs, chores, CI, tests, refactors | Ride the next release |

The release tag alone carries a `v` prefix, for example `v5.3.0`; release branch names and
changelog headings use the bare version number.

## Release procedure

1. Ensure target work is merged to `master` and CI is green.
2. Create `release/<version>`.
3. Update every module's `coordinates(...)` version and move `[Unreleased]` changelog entries
   under the new dated release heading.
4. Merge the release PR with `chore(release): <version>`.
5. Tag `master` as `v<version>` and push with tags.
6. Let `release.yml` create the GitHub Release.
7. Publish to Maven Central manually with `./gradlew publishAndReleaseToMavenCentral`.

Publishing remains a deliberate human action; Maven Central and signing credentials do not run
in CI.
