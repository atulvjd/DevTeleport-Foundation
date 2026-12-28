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

## Review the submission
The first coursework commit is `4eb56bd`. To verify the current revision in the local coursework repository, run the commands below. Expect ten Markdown paths and no pending changes. The companion ZIP contains the documents only.

```sh
git log -1 --oneline
git ls-tree -r --name-only HEAD
git status --short
```

For an oral review, use F02 as the example. A staged change and a later edit can coexist in one file. The working file preserves the later edit while the Git index preserves what was staged. Compare both after restore. If the destination already contains work, choose a fresh path and retry.
