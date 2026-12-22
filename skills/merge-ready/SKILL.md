---
name: merge-ready
description: Take a finished change through verification, cleanup, pull request review and CI. Use when implementation has settled and the user asks to get a branch ready to merge, run a review loop or show proof that the change works. Stop before merging.
---

# Merge ready

Read the repository's contribution and verification instructions. Identify the target branch, inspect the full change against it and include any uncommitted work in your review. Keep unrelated edits out of the pull request. Use only the permissions already granted for this task.

## Prove it works

Run the relevant project checks. Then try the change the way someone will use it, through the interface they use.

- For a fix, reproduce the failure on the base revision and repeat the same steps with the same inputs on the branch. If the original failure is unsafe or expensive to reproduce, use a regression test and explain what it covers.
- For a feature, show the intended result and an edge case or failure path. For a refactor, compare observable behavior before and after.
- For a visual change, capture each changed state. Inspect the screenshots at full size for clipping, overlaps, missing content and differences from the underlying data. Recheck anything suspicious before using the image as proof.
- For a nonvisual change, save the smallest useful evidence, such as a command with its output or a request with its response. Remove secrets and private data from all evidence before sharing it.

Fix regressions in scope and repeat the affected checks. Leave a reproducible example the user can try. Where possible, give them a direct link to a preview with safe sample data. Check that the steps still work after your own test run.

## Clean up and open the pull request

Run `disinfect` if available. Otherwise reread the diff and remove obsolete scaffolding, redundant checks and leftover debugging while preserving external contracts. Rerun the affected tests and project checks. Repeat the proof whenever behavior changes.

Commit and push the intended changes without bypassing hooks. Update the existing pull request or open one following the repository's template. Include the user-visible result and how you verified it.

If you cannot publish, continue the review and verification locally. Skip unavailable remote steps and report what remains unpublished.

## Review the change

Use the review method the user or repository specifies. Otherwise use an available independent reviewer when permitted, or do a separate self-review and disclose that choice. Respect any requirement for independent approval.

Use the user's round limit or five rounds by default. Each round covers the current diff against the target branch.

1. Give the reviewer the original request, constraints and prior findings. Ask for concrete failures, regressions and missing coverage, with a location and a way to reproduce each problem.
2. Check each finding against the code and expected behavior. Fix confirmed problems in scope. Record a short reason for declining a finding and separate unrelated issues from blockers.
3. Remove any unnecessary complexity the fixes introduced. Rerun affected checks, refresh the evidence and push the fixes before the next round.

Stop when a round needs no changes or you reach the limit. Report any unresolved findings and any fixes that have not had another review. Never describe a capped review as clean.

## Check the final revision

Confirm that the pull request head matches the revision you reviewed and includes all intended edits. A passing run on an older commit cannot verify unpublished changes. If someone else updated the branch, inspect the new diff before relying on earlier evidence.

Wait for checks on the current commit and inspect any failures. Fix failures caused by this change, retest and push. Review behavior changes within the round limit. After every push, check the new revision again.

For a suspected infrastructure failure, retry once if permitted. Report persistent failures with a link to the job and evidence for the cause. If CI is absent, inaccessible or still pending, say so. Only report green CI when the checks actually passed on the current revision.

## Hand back

Lead with the pull request link, short commit ID and whether it is ready. Name any blockers first, including missing required approvals or unverified behavior. Keep the rest short.

- Explain what changed and separate bug fixes from design decisions.
- Give the preview link or command, the steps to try and the expected result. Embed captioned screenshots or show the relevant output.
- Summarize cleanup, review method, round count, fixes, declined findings and checks. Say what you could not verify.

Leave the merge to the user unless they explicitly authorize it. Once the change merges, use `prod-check` if available and applicable, or follow the project's release verification instructions.
