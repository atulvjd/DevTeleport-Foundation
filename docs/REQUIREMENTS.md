# Requirements
## Discovery
The source developer wants to preserve work in progress. The receiving developer, often the same person, wants a separate working copy with known setup gaps. A Git clone misses local edits. A folder copy may carry credentials and machine-specific dependencies. A manual checklist depends on memory.

The product capabilities below come from the existing project. Priorities and metrics are proposed for the course demonstration. Frequency and time lost are unknown. Ask developers to reconstruct their last machine switch, count manual steps and identify the first failed command. Compare a manual handoff with the same fixture restored by DevTeleport.

## Functional acceptance cases
| ID and priority | Actor and goal | Given → action → expected outcome | Failure or denial |
|---|---|---|---|
| F01 Must | Sender reviews scope | Saved project with .env → preview default capture → see exclusions without values | Unsupported linked worktree is refused |
| F02 Must | Sender preserves work | Standalone repo with mixed edits → capture → encrypted snapshot available for transfer | Cancelled operation must not report success |
| F03 Must | Receiver restores independently | Valid snapshot and passphrase → restore to fresh path → saved files and Git state match | Wrong passphrase must not produce a usable checkout |
| F04 Must | Receiver checks fidelity | Restored fixture → verify and compare Git diffs → both diffs match source | Modified tracked file must be detectable |
| F05 Should | Receiver plans setup | Project with missing dependencies → review readiness → see pending actions | Declining installation leaves dependencies uninstalled |
| F06 Could | Developer saves repeated transfers | Existing base → capture incremental changes → restore with base available | Missing base must be reported |

## Rules and quality targets
- N01 — For ten disposable repositories, compare saved file bytes, HEAD, index diff, working diff and untracked files before and after restore. Require zero unexpected differences among included files.
- N02 — Use synthetic .env values, wrong passwords and a pre-existing sentinel file. Require zero secret values in normal previews and zero changes to the sentinel on denied restores.
- N03 — On two recorded Apple Silicon configurations, time five local capture and restore cycles for a 100 MiB fixture of 1,000 files. Proposed median under 60 seconds per cycle excluding transfer. Record disk type and free space.
- Possession of the snapshot and passphrase enables restore. Share only with a trusted recipient. Explicit inclusion of ignored files changes exposure. Default filtering cannot guarantee removal of every secret in history.

## Scope
Assume saved files, sufficient disk space and a standalone Git repository. The demo uses file transfer and local storage with no paid service. Won't include live memory, unsaved buffers or debugger continuation. Database dumps, Docker volumes and pairing are existing options outside this demo.

Which fixture sizes represent student projects? Can a second physical Mac be reserved? Confirm with the project owner before measuring N03.

## How to judge the pilot
N01 protects the distinction between staged work and later edits. N02 checks for accidental disclosure and loss of existing work. N03 tests whether a handoff can fit into a short lab break. The 60-second budget is provisional until students report their actual setup times.

**Proposed N04** — Disconnect the network for one local capture and restore using a prepared fixture. Require successful verification without an account or network request to a hosted service. This checks whether a student can work offline. Exclude dependency downloads and device pairing from this check.

Consider live session migration only if interviews show that saved state routinely fails to meet the need. It would require preserving process and external connection state beyond the snapshot model.
