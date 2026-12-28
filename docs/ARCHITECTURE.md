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

## Worked example and recovery
Fictional demonstration record, independent of the on-disk schema. At 10:00 UTC on 28 December, sender A captures full snapshot S1 with no base. Entry (S1, src/main.ts) points to the saved file. Its staged revision belongs to the Git index. At 10:05 receiver B tries restore R1 into an occupied folder. At 10:07 B retries as R2 in a fresh folder and verifies the staged diff. Both attempts reference S1. The destination and outcome belong to each attempt.

Keep these timestamps, operator aliases and outcomes in the demo notes. They illustrate the evidence to collect. The snapshot alone does not establish who performed a restore. A missing base is valid for a full snapshot only. A failed attempt has no successful verification time.

| Private local view | While waiting | Guard and safe next action |
|---|---|---|
| Capture review | Show inspection progress | If the root is missing, select an existing project. For an unsupported worktree, use a standalone fixture. Review exclusions before writing |
| Export | Show capture progress | If cancelled or out of space, retain the source, choose adequate storage and restart. Transfer only a completed file |
| Restore preview | Show snapshot inspection | If authentication fails, check the passphrase or obtain a fresh copy. If a base is missing, obtain it or request a full snapshot |
| Destination | Show the selected target | If occupied, preserve its contents and select a new path. After interruption, inspect remaining files before retrying elsewhere |
| Verify and setup | Show comparison in progress | On mismatch, keep both copies and inspect the differing paths. If setup is declined, leave it pending and review commands later |

The interface collects choices. The shared engine enforces path and snapshot checks even if the interface is bypassed. These are acceptance expectations. See [progress](PROGRESS.md) for the subset tested.
