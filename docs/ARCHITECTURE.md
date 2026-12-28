# Architecture and data
## Journey and component boundaries
A sender previews exclusions, captures a project and transfers the encrypted file. The receiver previews the destination, restores, checks differences and reviews setup.

```text
VS Code → CLI ───────────┐
Electron → local engine ─┴→ shared TypeScript core
                             ├─ filesystem and Git inspection
                             ├─ snapshot writer / reader ↔ .dtp file or store
                             └─ restoration → independent workspace → verification
```

## Operation lifecycle
1. The interface collects a root and output location. Inspection evaluates supported Git layout and exclusions. Dry run lets the sender correct scope before writing.
2. Capture packages selected saved files and Git state. A hidden passphrase prompt keeps the value out of arguments. A failed write must leave the operation visibly incomplete.
3. The receiver selects a snapshot and target. Preview requirements, validate paths and check that any required base is available. On failure, correct the input and retry in a fresh destination.
4. Restore reconstructs files and Git state. Verification compares the result. Readiness lists remaining setup. Installing dependencies or starting a project requires separate approval.

## Logical data model
These identifiers describe relationships for the assignment. They are independent of the serialized field names. The local file workflow needs no central application database.

| Record | Logical key | Relationship and constraint |
|---|---|---|
| Snapshot | Snapshot identity | One project capture, optional base snapshot for incremental data |
| File entry | Snapshot and relative path | Many per snapshot, must stay inside the destination |
| Git state | Snapshot identity | Optional for a non-repository, distinguishes HEAD, index and saved working tree |
| Restore attempt | Operation identity | Many attempts per snapshot, each with its own target and outcome |

Concurrent edits during capture risk an inconsistent handoff. Save and pause edits for the demo. Use a fresh target per attempt. A late progress event must never change a completed operation back to running.
