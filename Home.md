<div align="center">

<img src="https://raw.githubusercontent.com/SpartanLabsGaming/MyGameTools/master/docs/brand/spartan-gaming-logo.png" alt="Spartan Gaming" width="140">

# GameTools

[![Maven Central](https://img.shields.io/maven-central/v/io.github.spartanlabsgaming/gametools?label=Maven%20Central&color=a3182a)](https://central.sonatype.com/artifact/io.github.spartanlabsgaming/gametools)
[![Docs](https://img.shields.io/badge/docs-Dokka-b87333)](https://spartanlabsgaming.github.io/MyGameTools/api/)
[![Website](https://img.shields.io/badge/website-GitHub%20Pages-a3182a)](https://spartanlabsgaming.github.io/MyGameTools/)

</div>

GameTools is a Kotlin/JVM framework layer for 2D multiplayer games. It provides a game-object
model, stats and buffs, spatial indexing, deterministic simulation support, maps and zones, and
UDP networking.

## Start here

- [[Architecture]] — modules, layering, and the principal runtime types.
- [[Roadmap]] — the phased evolution from foundations through scale hardening.
- [[Contributing]] — development workflow, issue structure, branches, commits, and tests.
- [[Release-and-Versioning]] — version semantics and the release procedure.

## Install

Use the umbrella artifact for the complete framework:

```kotlin
dependencies {
    implementation("io.github.spartanlabsgaming:gametools:5.1.0")
}
```

For a smaller dependency surface, use `gametools-core` without networking, or layer
`gametools-net` on top of core.

## Documentation

- [Repository README](https://github.com/SpartanLabsGaming/MyGameTools#readme) — features,
  examples, installation, and build commands.
- [Dokka API reference](https://spartanlabsgaming.github.io/MyGameTools/api/)
- [Project website](https://spartanlabsgaming.github.io/MyGameTools/)
- [Issue tracker](https://github.com/SpartanLabsGaming/MyGameTools/issues)
- [GameTools Roadmap project](https://github.com/orgs/SpartanLabsGaming/projects/1)
