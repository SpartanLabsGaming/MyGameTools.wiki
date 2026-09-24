# Architecture

GameTools is a Gradle multi-module Kotlin/JVM library. Depend on the umbrella artifact for the
entire framework, or select the narrower modules required by an application.

| Module | Maven coordinate | Responsibility |
| --- | --- | --- |
| Core | `io.github.spartanlabsgaming:gametools-core` | Game objects, stats, events, deterministic simulation, `EntityId`, and spatial indexing |
| Net | `io.github.spartanlabsgaming:gametools-net` | UDP `GameServer`, input, snapshots, and typed client commands |
| World | `io.github.spartanlabsgaming:gametools-world` | Tiled maps, terrain, static geometry, spawn points, zones, and zone indexing |
| Umbrella | `io.github.spartanlabsgaming:gametools` | Re-exports the modules above for one dependency |

## Runtime model

The main entity hierarchy is:

```text
GameObject -> VisibleObject -> Actor -> Alive
                          \-> Projectile
```

- `GameObject` supplies location, activity, and the tick lifecycle.
- `VisibleObject` adds renderable properties and nested sub-objects.
- `Actor` adds movement and an explicit standing `Intent`.
- `Alive` adds combat stats, ownership, faction, attacks, and death behavior.
- `Projectile` variants represent traveling, damaging entities.

`World` owns game objects, assigns stable `EntityId` values, maintains a pluggable
`SpatialIndex`, drives ticking, and publishes `GameEvent`s through its synchronous `EventBus`.
`SimulationLoop` is an optional fixed-timestep driver; applications may call `World.tick()`
themselves.

## Extension seams

The framework is designed so game-specific policy stays in an application:

- `SpatialIndex` supports the default quadtree adapter and a uniform-grid implementation.
- `Space` describes a bounded playfield; `TiledMap` is the supplied implementation.
- `WorldSystem` lets optional systems attach to a `World` without hardcoding them into core.
- `ClientCommand` is an open, serializable command protocol; applications register their own
  commands alongside the standard ones.
- Events let networking, scoring, and AI react to simulation behavior without coupling to its
  implementation.

See the [README architecture section](https://github.com/SpartanLabsGaming/MyGameTools#-architecture)
and the [Dokka API reference](https://spartanlabsgaming.github.io/MyGameTools/api/) for API-level
details.
