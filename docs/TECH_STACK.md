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

## Decision matrix for the handoff demo
Start with two mandatory outcomes. The receiving Mac must recover staged and unstaged changes (F02) and the transfer must be encrypted (F03). A Git clone alone fails F02. A plain folder archive fails the encryption requirement. Both DevTeleport options below are eligible only when the receiver has every required file, including the base for an incremental restore.

Scores run from 1 (poor fit) to 5 (strong fit). Recovery has the greatest weight because a missing dependency can block the entire demonstration. Ease of explanation comes next because a classmate must be able to reproduce the handoff. Repeated transfer size matters less for a one-off demo.

| Candidate | Independent recovery 50% | Ease of explanation 30% | Repeat transfer efficiency 20% | Weighted score / 5 |
|---|---:|---:|---:|---:|
| Full snapshot | 5 | 5 | 2 | 4.4 |
| Incremental with base | 3 | 3 | 5 | 3.4 |

Full snapshot calculation — 5 × 0.50 + 5 × 0.30 + 2 × 0.20 = 4.4. Base dependence is documented in the source repository’s docs/WORKSPACE-READINESS.md. Ratings are estimates. The local restore test supports feasibility, without establishing a speed advantage.

**Experiment for D03.** Capture the same fixture twice with one changed file. Compare the bytes sent for the second full capture against an incremental capture with a base already at the destination. Verify both results against N01, then repeat with the base absent. Reconsider the default for repeat users if incremental transfers save at least half the bytes and the receiver can reliably identify the correct base.

## Deployment and extra tools
The desktop renders local controls and progress on the client. Local file capture needs no web server. A network failure can interrupt a separate transfer. Keep the completed local file and retry the transfer before opening the received copy. The core coordinates file I/O and Git subprocesses. Trace a failure by operation, phase and redacted error before investigating the host UI. Profile large captures before moving CPU-heavy work into another service.

A central database would simplify shared searches but introduce connectivity and account management. For F04, read the selected manifest and compare its included paths with the restored tree. This directly answers which files differ. Cross-user search is outside the demo. Defer a hosted index until measured lookup delays justify maintaining one.
