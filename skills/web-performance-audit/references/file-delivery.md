# Browser file delivery and resumable work

Start with the action the user requested. Choose the relevant checks below.
Record the entry, role, expected object and version, actual outcome, failed stage
and retry count. Keep private addresses, credentials and raw files out of reports.

## A server test succeeds but the browser fails

1. Trace the path. A browser calling its own application and a browser sending
   bytes directly to another origin exercise different policies. For a direct
   request use the actual site origin (scheme, host and port), method, headers
   and credential mode. Match them to the deployed storage configuration.
2. In a fresh browser context inspect the preflight **if required**, the actual
   request and the response the application can read. Check exposed response
   headers when the client needs a receipt or filename. A cached preflight or
   a simple GET can legitimately have no OPTIONS request. A shell client
   succeeding says nothing about what a browser may read.
3. If the browser stops before sending bytes, check the preflight and page
   policy. If bytes were sent but the reply is unreadable, check storage
   before retrying. A storage rejection needs separate credential, expiry
   and protocol checks. Keep access limited to intended callers. Browser
   origin policy cannot enforce file ownership.
4. Test from the intended origin and a disallowed one using a disposable
   fixture. Verify the permitted application's actual readback and a separate
   unauthenticated or wrong-account denial for private data. For an application
   proxy, test its access checks and server-side storage separately.
5. In routine browser tests choose the smallest valid file that exercises the
   intended path. If the client switches transports above a size threshold,
   cross it and inspect the actual destination. Watch for either success or a
   visible error under one deadline. Report the error as soon as it appears.
   Use a separate, configurable near-limit case to test capacity. A live test
   that writes files needs an explicit target and permission to create and
   clean up the fixtures. Check both before dispatch and in the test itself.

[Browser cross-origin requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)

## Preview and download have different acceptance tests

- For a private preview, fetch through the authorized route. Check the intended
  image or document actually decodes. Revoke temporary object URLs on replacement,
  removal and teardown. Verify withdrawal and access from a separate session.
- For a download, start listening for a browser download **before** clicking.
  Wait for completion, compare the suggested filename with the expected safe
  name, save into a test directory and read back the file. Check expected type,
  size and digest or parse the intended content for generated documents. A PDF
  opened in a tab, an empty file or a login page saved with a PDF extension fails.
- Prefer an authorized attachment response for large files. If the application
  saves a bounded blob, check the response before saving and revoke the object
  URL after use. Test an expired session and a non-ASCII filename. Preserve any
  original access restrictions. A preview-only feature needs no download test.
- If the browser test fails, isolate authorization, fetching and saving. With a
  test save function, verify that the intended name and bytes reach it once on
  success and that a denied or interrupted fetch never calls it. Repeat in the
  browser to catch popup blocking and inline display.

[Attachment filenames](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Disposition)
and [browser download events](https://playwright.dev/docs/downloads).

## A job times out or a receipt is lost

- Separate transfer, storage acceptance, application registration and visibility.
  Persist an operation identity scoped to actor, destination and expected bytes.
  On an ambiguous write, reconcile that operation against authoritative state.
  Reuse a matching result, stop on a mismatch and leave an inconclusive read
  pending. Resend only after confirmed absence with safe replay semantics.
- In an isolated test, let a small valid file reach storage and suppress only
  its success reply. Retry once. Count byte transfers, resulting objects,
  records and visible effects. Verify access, then remove only owned fixtures
  and confirm cleanup. Measure large-file throughput in a separate experiment.
- For imports with multiple required inputs, stage work privately. Keep the last
  complete version readable. Publish the new version in one guarded write that
  rechecks ownership, source revision, approval and current state. If another
  writer wins, reconcile before continuing. Give every pending state an exit
  on cancellation, replacement or loss of eligibility. Optional inputs may be
  omitted only under the project's explicit completeness rule.
- Save progress at completed units, with a durable list of deferred items.
  Cap attempts and elapsed time even when every item is cached or fails.
  Distinguish an invalid source, temporary transport failure, expired access
  and local storage failure. A status code alone cannot establish permanence.
  Do not spend a source item's retry allowance on a local outage. Preserve
  attempt history and a fixed cutoff for manual retries across pages so a new
  failure cannot be selected again in the same pass.
- Inventory every writer and reader affected by a visibility change, including
  bulk paths, sync, exports and old records. Try the common input, the oldest
  supported shape, a stale completion after an edit and an interrupted resume.

## Many fast calls make one slow action

Trace one complete operation. Count dependent client round trips and measure
gateway, service, database and transfer time on the same requests. If the
network dominates, compare a server-coordinated path that preserves authorization
and step order. Bound its deadline below the platform limit. Hand back the same
operation and checkpoint if time runs out. If conversion dominates, optimize
that stage first. Batching calls cannot remove conversion time.

For independent items choose concurrency from measurements and provider limits.
On lost authorization or an uncertain write stop assigning affected work,
collect in-flight outcomes and distinguish saved, failed, unknown and unstarted
items. Check a shared dependency collision and a retry after partial success.
