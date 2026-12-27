# Measuring page speed without hiding outages or operating cost

Use this checklist when a baseline looks unusually fast, when a fix moves work to a later interaction, or when usage rises without matching demand.

## 1. Verify the journey before timing it

Write one expected outcome per step. For example, a reader should see the right course, open the lesson and reach its exercise. Probe only dependencies the journey actually uses. A static page can be complete without an API. Compare the expected content identifier and nonempty response shape as well as HTTP status. Probe a static document, its data source, a current image and a server-rendered page independently. A cached document can survive a suspended API. A small error response can look very fast.

Record failed journeys alongside timings. Never replace outages with zero duration or silently drop all failures. If an input fails, continue independent checks, mark dependent results unknown, and pause rollout. Save safe error categories and request times, without tokens, submitted details or raw account responses. Recheck from a second location when transport is in doubt.

## 2. Choose the experiment that can change a decision

| Observation | Compare | Accept only if |
| --- | --- | --- |
| Hero appears late | Resource discovery, connection, server wait, transfer and paint in the same trace. Compare selected URL and preload with actual display size. | Earlier paint survives cold and warm tests. Other critical requests are not starved. |
| Hidden gallery transfers large files | Count bytes by user action before and after moving full variants behind intent. Check touch, keyboard, zoom, back navigation and failed fetch. | The correct first image still arrives early and opening the next photo is responsive. |
| Interaction is slow | Split input delay, handler and presentation. Identify the long task before splitting a bundle. Include first open and subsequent opens. | User sees immediate feedback, retry works and delay was not moved to the first click. |
| Slow mobile or overseas traffic | Fix region, device, browser version, throttle, build, data, compression and cache state. Compare delivery paths with and without edge hits. | The same URL serves the right bytes, even after a release or withdrawal. No shared caching of private assets. |
| No field data | Use an isolated browser and trace, then first-party aggregate measurements with the site's consent controls. | Report period, device class, sample count when available and missing metrics. Exclude missing interactions from latency samples. Derive percentiles from pooled observations or mergeable distributions, never by averaging daily percentiles. Do not label lab results as field results. |

Keep one row per pair with run ID, UTC, route class, network, cache, version, success, LCP element and timings. Alternate order. Set the primary metric and interaction guardrails before running. Report paired deltas, median and slow tail, including counterexamples. Repeat with a new window if normal variation can reverse the sign. A smaller bundle is evidence of bytes saved, not a percentage improvement in page speed.

## 3. Compare application work with customer demand

Graph request volume, database reads, billed read units and queued jobs in the same timezone. Check both idle and active periods. Compare the step change with rollouts and scheduled jobs, including unsuccessful deployments that may have shifted traffic. A service marked running can still reject real requests.

Estimate idle polls/hour as workers × replicas × 3600 / (sleep seconds + average query seconds). Compare with measured operations. A query can read many documents or index entries. Never equate operations, documents, billed units and currency. Isolate one change in a safe environment. Consider sharing an idle reader, bounded backoff with a wake signal, or push delivery. Preserve concurrency under load. Measure first job after silence, burst throughput, fairness, retries, duplicates, cancellation and queue age. A lower bill at the expense of delayed jobs needs an explicit tradeoff.

Restore service through the account owner if quota is exhausted. Re-test data, render, unaffected journeys and the interrupted job before resuming releases. Check the rate again in a comparable window. Keep the incident open if the trigger remains unknown.

## 4. Refresh the practice

Compare [web.dev](https://web.dev/articles/vitals), [Web Quality Skills](https://github.com/addyosmani/web-quality-skills), [Vercel React guidance](https://github.com/vercel-labs/agent-skills) and the [web-vitals collector](https://github.com/GoogleChrome/web-vitals) with the actual stack. Record upstream revision, applicable condition, local evidence, rejected alternatives and retest trigger. Use React guidance on traced React work. Do not move static pages to React to apply it.

Keep vendor names, real URLs, traffic numbers and deployment privileges in the project. Promote a rule after it survives a new example and a counterexample. For a new site, test a fast 503, a cache hit with a broken API, and a valid static-only site that needs no API. Preserve an earlier method when it still wins under another condition.
