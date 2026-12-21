---
name: prod-check
description: After a pull request merges, confirm the change is live, test it in production and report regressions with evidence. Use when the user asks to verify a deploy, check a release or make sure a merged fix works for users.
---

# Prod check

## Plan the check

Read the merged change and the project's release instructions. Identify the revision that landed on the target branch, accounting for squash or rebase merges. For multiple pull requests, track each change separately.

Turn the pull request's verification steps into a short test plan. Include the original reproduction for a fix, the expected outcome and the neighboring flows most likely to break. Identify which components must ship and which users, regions or feature flags determine who sees the change.

## Confirm what is live

Wait for each affected component to roll out. If a deployment fails, report the failing step, link to the run and quote the relevant redacted error. If a manual release is pending or you cannot keep watching, say what is still pending. This check does not authorize a deployment.

Production can still serve an older version after a successful deploy. Check the running version, deployment history or published artifact for the target audience. Look for partial rollouts and later rollbacks.

When production exposes a Git revision, set `landed` and `live` to the corresponding commit IDs. Check their ancestry in a checkout with the full history of both commits.

```sh
git merge-base --is-ancestor "$landed" "$live"
```

Exit status 0 confirms ancestry, 1 means the landed commit is absent from that history, and other errors leave the comparison unresolved. For releases built from cherry-picks or other rewritten history, use release records that map the change to the live artifact. Check for subsequent reverts even when ancestry matches.

For each test, confirm that all the components it depends on reached the test audience. If any failed to deploy, are still rolling out or have an unknown version, mark that test blocked and explain why. Continue with independent tests on confirmed releases.

## Test like a user

Run the plan against the live version through the actual interface, endpoint or released tool. Use an authorized test account and isolated sample data. Prefer read-only checks. Skip and report any step that would touch customer data, spend money, send messages or cause irreversible changes without explicit permission.

- Compare each result with the expected behavior. Check the affected neighboring flows too.
- Watch for new errors in the client, requests and available service logs. Compare with the period before release to distinguish regressions from pre-existing issues. Mark uncertain causes as unknown.
- Capture each changed visual state live. For other changes, record a short command result, response or log excerpt. Redact sensitive details before sharing any evidence.

## Report

Lead with the verdict for each change. Say whether it works, fails, works only in part, is still rolling out or could not be verified. Include the pull request, live version, test audience and time checked.

Put broken core flows first. For each problem, give the user impact, reproduction steps, expected and actual results, evidence about the cause and a suggested next action. Embed captioned live screenshots or include the relevant output. Finish with what passed and what you skipped and why.

Keep diagnosis separate from remediation. Recommend a rollback for a serious regression when appropriate. Only fix, redeploy or roll back with authorization.
