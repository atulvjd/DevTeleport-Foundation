# Progress
## 2026-12-28 — Step 21 review
The first coursework commit is `4eb56bd`. The application repository has a separate history. Its HEAD is `5658537` with local work toward 0.2.7, so the results below apply to the current working copy. No application files were edited for this review.

From the application root, the following command passed three tests with zero failures and zero skips.

```sh
node --test --test-name-pattern='independent Git restore|wrong password, corruption|ignored directories' tests/core.test.ts
```

- F01–F02 — ignored directories and explicit exclusions were checked. The mixed-edit fixture also checked .env omission.
- F03–F04 — independent Git restore, staged diff, status, verification after a modification, wrong password, corruption, dry run and overwrite protection were exercised.
- [D01 and D02](DECISIONS.md) have local evidence. [D03](TECH_STACK.md) remains a proposal. The examples do not establish all [quality targets](REQUIREMENTS.md).
- Pending — F05–F06, N01–N04 in full, interviews and the proposed transfer comparison. Atul should confirm second-Mac availability, then repeat the [demonstration](../README.md) on both machines. These are follow-up validation tasks outside the document submission.

## 2026-12-28 — Course foundation
- Documented the existing DevTeleport application at source commit 5658537. The package manifest identifies v0.2.6. The README title still references an older release.
- Ran npm run check in the source repository. TypeScript and the desktop and extension syntax checks passed.
- The existing docs/RELEASE-0.2.6.md records 24 stages and 134 tests passed. Those results belong to the earlier release run. The complete suite was not rerun for this assignment.
- No application changes made. Physical two-Mac acceptance, interview data and N01–04 measurements remain unverified here.
- Next action for the project owner — prepare the mixed-edit fixture described in the README and arrange access to a second Mac. Related decisions D01–D03.
