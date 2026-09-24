# Roadmap

The [GameTools Roadmap project](https://github.com/orgs/SpartanLabsGaming/projects/1) is the
live status board. This page summarizes the planned delivery sequence; the
[roadmap source document](https://github.com/SpartanLabsGaming/MyGameTools/blob/master/docs/framework-vision-and-roadmap.md)
remains the detailed design source.

| Phase | Outcome | Status |
| --- | --- | --- |
| 0 — Foundations | Entity identity, events, deterministic ticking, fixed timestep, and combat fixes | Delivered |
| 1 — Map & space | `gametools-world`: maps, zones, incremental spatial index, physics, and vision | In progress |
| 2 — Rich combat | Combat module, damage model, threat, respawn, and kill credit | Planned |
| 3 — Authoritative networking | Binary snapshots, deltas, input reconciliation, interest filtering, and sessions | Planned; requires WebTools transport work |
| 4 — AI & pathfinding | Grid A*, flow fields, path following, targeting, and idle behavior | Planned |
| 5 — Persistence | Player/snapshot stores, zone persistence, and session restore | Planned |
| 6 — Abilities & items | Abilities, effects, inventory, equipment, and item stats | Planned |
| 7 — Scale hardening | Simulation sharding, codec tuning, and medium-target performance tests | Planned |

## Planning rules

- A multi-PR design has one tracking issue with its implementation work as sub-issues.
- Milestones identify the target release; tracking issues may span multiple releases.
- The Project records cross-initiative status with `Status`, `Initiative`, and `Phase`.
- Dependencies use GitHub sub-issue and *blocked by* links, not prose alone.
- Planning and documentation PRs use `Refs #N`; only the implementation PR uses `Closes #N`.

Phase 3 begins only after its required WebTools transport changes are released. See the detailed
roadmap for those upstream dependencies and the phase-level open decisions.
