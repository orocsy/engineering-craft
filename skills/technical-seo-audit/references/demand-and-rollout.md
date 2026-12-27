# From a platform report to a decision

## Separate the questions

Establish publication intent independently of the page under test. Compare the
approved host, environment, audience and expected URL list with the generated
pages. An accidentally public preview can agree with its own canonical links
and sitemap. Test one expected public URL and one deliberate exclusion when
both exist. If intent is unknown, report the exposure and leave changes pending.

1. Is the correct public URL served? Capture the HTTP response, first HTML, actual canonical, crawler directives and internal links. Keep a stable sample across homepage, service, category, detail and editorial pages. Keep archived and account URLs as negative controls.
2. Did the search engine index it? Read the indexed URL record, selected canonical and crawl date. Log live eligibility, sitemap read date, submission receipt and search appearance independently.
3. Did the intended audience see it? Compare equal complete periods with identical search type, property, country and device filters. Use the property chart for totals. Keep page aggregates and AI reports separate. Some queries are omitted. Verify each query/landing-page pair with a filtered report or joint export. Never join two rankings by row order.
4. What action follows? Match the query to its intended action. If a search for class registration lands on a tutorial, check whether the registration page is discoverable before rewriting the tutorial. When a relevant page ranks well but attracts few clicks, test one title or summary against a baseline and comparable unchanged pages. Report counts and change dates alongside rates. Choose review windows from crawl frequency, seasonality and volume. Deduplicate confirmed outcomes. Report unknown sources separately and avoid inferring visitor identities from search queries.

## Triangulate Bing

- In Webmaster Tools separate site-restricted lookups from acquisition demand. List dates and the filters used. A site query can account for all reported impressions.
- Compare Site Explorer totals with folder drilldowns and exact URL exports. Counts can disagree. A URL blocked by robots can still have an older index entry. Do not assign an unmatched warning to it just to balance totals. A Site Scan is a different sample.
- Check the union of child sitemaps and the platform's last successful read. Parent and child counts overlap. A current site can contain more URLs than an earlier platform snapshot.
- IndexNow receipts, local dry runs and the sender's execution log answer different questions. Compare per-day volumes, changed URLs and sender before enabling a second sender. Preserve a durable baseline, coalesce unchanged/repeated deliveries and verify one genuine change with a receipt. Consult the IndexNow protocol documentation for response codes. Require authorization for notifications.

## Prove an edge migration before changing the main domain

Use an authorized staging host kept out of search. Require access control for private data. Keep path, query order and escaping. Compare GET and HEAD and check the real HTTPS destination, certificate and body. Watch for transient 307 or cached HTTP 200 during propagation. Re-test a cold URL and a warm URL with changed query parameters. Verify redirects before and after a cache hit. Check unsafe methods only against an isolated inert route. Check role-based access and freshness of withdrawn media. Compare route versus domain headers, provider defaults and cache keys. Establish a rollback and check deployment and restore tools still recognize the new transport. Do not copy test noindex into production.

## Update the playbook

Record the symptom, source and date, competing explanations, discriminating test, result, limits and recheck condition. Keep local customer values in the project. Retain contrary observations. Upgrade shared guidance only when its preconditions can be stated and demonstrated. Cross-check against [Search Console performance](https://support.google.com/webmasters/answer/7576553) and [Google redirect behavior](https://developers.google.com/search/docs/crawling-indexing/301-redirects) when vendor behavior changes.

## When a sitemap suddenly stops parsing

Check each response status and content type before parsing the body. Reject login pages, error HTML served with status 200, malformed XML and unexpected roots. Distinguish a valid empty set from failed reads. Preserve identity, protocol, time and a safe error category. Read the parent and each child separately. Report a failed child as unavailable, never as an empty list or a deletion event. Hold any change notifications until a trustworthy full snapshot is available. Compare representative HTML and public data from a second location. Revalidate before submitting a repaired sitemap.

Keep repeated X-Robots-Tag headers separately. Apply global and crawler-specific restrictions together for each intended engine. A restriction for one crawler cannot protect a staging site from all others. Include a scoped directive without whitespace after the colon and an independent unscoped header in regression tests. Check the initial page as well as the platform's latest record. See [Google's robots directives](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag).
