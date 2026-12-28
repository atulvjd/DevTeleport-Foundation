# Engineering practices
Use disposable fixtures and a fresh destination. Record initial Git status and both diffs. Keep capture scope visible. Never print passphrases, embed credentials in arguments or commit real snapshots.

Keep path validation and exclusion rules in the shared engine. Clients display pending, empty, cancelled, failed and completed states. Offer retry after correcting the destination. Ignore stale progress after completion.

For each requirement, exercise success and failure. For F03 also test cancellation and invalid destinations. For F05 verify that declining an action launches no installer.

## Verification
In the application repository, npm run check checks TypeScript and host syntax. The broader npm test suite is separate. In the coursework repository review git diff --cached, run git diff --cached --check and inspect git ls-tree -r --name-only HEAD. Explain changes before committing.
