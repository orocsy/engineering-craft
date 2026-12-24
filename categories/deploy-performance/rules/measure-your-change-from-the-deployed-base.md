# Measure your own change from what is deployed, not from a busy release head

**Category**: deploy-performance
**First seen**: 2026-11-11 in `channel` (PR #82)
**Risk**: P1 — a measurement deploy that also ships other people's unreleased work

## The Lesson

The release branch was 26 commits ahead of the deployed `test` branch, including
undeployed site and assistant changes from other sessions. Deploying the release head to
time a speed change would have shipped all of that, and mixed its effects into the
measurement. Branching from `test` and fast-forwarding `test` to that branch deploys
exactly one change; it merges into the release branch afterwards.

A related trap: PR CI tests the merge with the base branch. When the base itself is red
(here, two unformatted files from another contributor), your PR shows red for problems
that are not in your diff. Check which files the failure names before changing anything.

## Why It Happens

The release branch is where work "goes", so it looks like the natural base. On a shared
release flow it is also where unfinished work waits.

## The Fix

```bash
git log --oneline origin/test..origin/release   # what deploying the release head would add
git switch -c perf/x origin/test                 # base the measured change on what is live
```

Fast-forward the deploy branch to your branch only, measure, then merge into the release
branch.

## Examples

- 2026-11-11 (`channel` #82) — branch based on `test`; the PR's lint failure came from
  release-branch files outside the diff.
- Follow-up — two website deliveries from the same feature branch finished in
  about 23 and 45 minutes. A matching branch name does not hold the artifact
  delta or transfer conditions constant. Compare the exact deployed SHA and
  speed-up commits, changed paths and bytes, backup reuse, upload batches,
  provider retries and verification time. Use archived artifacts for this
  comparison before considering another release.

If a shared revision changes many otherwise identical pages, compare two complete
builds in which one record changes. Limit the change marker embedded in each
document to that page's inputs. Keep the group-wide inventory marker where
recovery validates the full group. Check both publication size and recovery
compatibility with the same local build outputs.

Apply the same comparison to scripts with content hashes in their names.
Change a leaf feature in two otherwise identical local builds and trace any
changed shared entry back to its dependency. Keep feature code out of manual
chunks used by unrelated pages. Confirm the feature still works in the built
browser app and count the pages that genuinely load it. The first rollout of
the split can still rewrite a shared entry as references move.
