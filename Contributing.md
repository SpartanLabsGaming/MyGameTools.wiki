# Contributing

The authoritative contributor agreement is
[CONTRIBUTING.md](https://github.com/SpartanLabsGaming/MyGameTools/blob/master/CONTRIBUTING.md).
This page is a quick reference.

## Workflow

1. Start every unit of work as an issue.
2. Create a short-lived branch from `master`.
3. Implement, test, and document the change.
4. Open a pull request with a Conventional Commit title.
5. Rebase on `master`, ensure CI passes, merge with a merge commit, then delete the branch.

`master` is always releasable. There is no `develop` branch.

## Branches and commits

| Purpose | Branch prefix |
| --- | --- |
| Feature | `feature/<issue#>-<slug>` |
| Bug fix | `fix/<issue#>-<slug>` |
| Tooling or dependency work | `chore/<slug>` |
| Documentation | `docs/<slug>` |
| Release | `release/<version>` |
| Hotfix | `hotfix/<version>` |

Use Conventional Commits: `feat`, `fix`, `perf`, `refactor`, `docs`, `test`, `build`, `ci`, or
`chore`. Use `feat(scope)!:` plus a `BREAKING CHANGE:` footer for breaking changes.

## Tests

JDK 23 and the Gradle wrapper are required.

```bash
./gradlew componentTest deterministicTest
./gradlew integrationTest e2eTest nonfunctionalTest
./gradlew test
./gradlew build
```

Tests follow the five-level hierarchy under
`com.spartanlabs.gaming.testing.<level>`. Networking test tasks bind fixed UDP ports and are
serialized by the build.

## Documentation

Keep README and module documentation current whenever a change alters the public shape. Public
APIs require KDoc; `./gradlew dokkaGeneratePublicationHtml` validates generated API docs.
