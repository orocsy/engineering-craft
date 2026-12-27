# Measure from the deployed version

**Category**: deploy-performance
**First seen**: 2026-11-11 during a shared website release
**Risk**: P1 — a measurement deploy that also ships other people's unreleased work

## The Lesson

A release branch held unrelated work queued after the last deployment. Shipping that head to measure one change would have released extra work and confounded the result. Identify what each affected service actually runs before choosing a comparison.

## The check

1. Read the active version, source revision, build inputs and artifact identity from the release system. Check for another rollout in progress. Branch names alone do not identify the running code.
2. Compare the candidate to that source. Inspect unrelated differences, including content, runtime flags and configuration. Check a failing integration test against the base before attributing it to the change.
3. Use archived artifacts or an isolated paired build first. For an authorized rollout, use the project's supported promotion and recovery process. Compare the intended artifact with live content before timing it. Report a mixed rollout separately.

## Examples

- Two deliveries from the same feature branch differed substantially in duration. Compare changed paths and bytes, backup reuse, upload batches, provider retries and verification time. Check whether the optimization actually ran.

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
