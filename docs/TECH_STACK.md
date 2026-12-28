# Technology investigation
The existing implementation constrains the choices. The comparisons below explain the trade-offs for a small student team.

| Layer | Alternatives | Existing choice and cost | Reconsider when |
|---|---|---|---|
| Interface F01, F05 | CLI alone is easy to distribute but makes detailed review harder. Native Swift adds separate UI integration | Electron plus CLI and VS Code offers visual review and automation at the cost of packaging and testing multiple hosts | Desktop footprint outweighs shared tooling |
| Engine F02–04 | Separate host implementations duplicate rules. Rust adds a native build pipeline | Shared Node.js and TypeScript core reduces duplication. Source CLI needs Node 24+ and desktop packaging must include a runtime | Profiling identifies a sustained engine bottleneck |
| Storage F02–03 | Hosted database adds accounts, network availability and operations. Plain folder copying lacks a portable encrypted boundary | Local encrypted .dtp files avoid a hosted service. Users manage storage, transfers and passphrases | Centrally managed team access becomes a requirement |
| Repeated capture F06 | Full snapshots simplify recovery but repeat unchanged content | Optional incremental snapshots reduce duplication but require base retention | Missing bases outweigh space savings |

## Evidence
Source repository at 5658537 — package.json, README.md, docs/WORKSPACE-READINESS.md and docs/RELEASE-NOTES-0.2.6.md. The source check is recorded in [progress](PROGRESS.md). Performance comparisons remain unmeasured. See [decisions](DECISIONS.md).
