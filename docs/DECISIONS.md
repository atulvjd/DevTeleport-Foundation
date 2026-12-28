# Decision log
Recorded 2026-12-28 by the project owner’s documentation assistant. D01 and D02 describe existing design choices. D03 proposes the course demonstration.

## D01 — Preserve Git state
F02 requires the boundary between staged and unstaged edits. A clone loses local work and a plain source export omits the index. Capture standalone Git state with saved files. This adds compatibility checks. Revisit supported layouts when users need linked worktrees.

## D02 — Local encrypted file
F03 needs a transferable artifact. A hosted service would require account and storage administration. A local encrypted file works offline but a lost passphrase cannot be recovered. Revisit if managed recovery becomes essential.

## D03 — Start the demo with a full snapshot
F06 saves repeated data but introduces a base dependency. A full snapshot makes the first restore independently reproducible. Add incremental measurements after the full round trip passes N01.

## Review register
Atul Sahu is the project owner for review. These entries document the design as observed on 2026-12-28. They do not imply personal approval of the proposed demo.

| ID | Status | Evidence and reason to reopen |
|---|---|---|
| D01 | Existing implementation | Mixed Git state test passed. Reopen if a required repository layout fails the comparison |
| D02 | Existing implementation | Wrong-password test passed. Reopen if account-based recovery becomes mandatory |
| D03 | Proposed | See the [weighted comparison](TECH_STACK.md). Reopen after measuring repeated transfer size and base availability |

If a choice changes, retain the original entry and add a dated replacement with its owner and superseded ID.
