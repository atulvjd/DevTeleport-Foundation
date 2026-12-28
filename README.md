# DevTeleport
Advanced Programming · Project foundation · Atul Sahu

## Project statement
A developer stages a fix, edits the same file again and creates an untracked test. On another Mac, cloning the repository brings back the last pushed commit. The developer still needs to reconstruct which edits were staged, find the test and rebuild the environment.

DevTeleport captures saved project state in an encrypted .dtp snapshot. The developer transfers it, previews the restore into a separate directory and verifies the result. Success means the developer can inspect the same staged and unstaged changes and see what setup is still needed before running the project.

## Demonstration
Use a disposable standalone Git repository. Stage one line, save a second edit and create a new test file. Record both Git diffs and the untracked filename. Preview capture, review exclusions, then capture and restore to a fresh directory. Compare both diffs and the test contents. Change the restored file and confirm the original remains unchanged.

## Guide
- [Requirements](docs/REQUIREMENTS.md) and [release boundaries](docs/ROADMAP.md)
- [Architecture](docs/ARCHITECTURE.md), [stack](docs/TECH_STACK.md) and [decisions](docs/DECISIONS.md)
- [Practices](docs/BEST_PRACTICES.md), [assistant rules](AGENTS.md) and [context](AI_CONTEXT.md)
- [Progress and evidence](docs/PROGRESS.md)

This Step 21 repository documents the existing v0.2.6 project. Application code lives separately in devteleport. Run git log -1 --oneline and git ls-tree -r --name-only HEAD here to inspect the ten-file submission.
