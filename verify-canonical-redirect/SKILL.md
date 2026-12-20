---
name: verify-canonical-redirect
description: Verify redirect and canonical signals for an intended public URL migration or duplicate page. Use for read-only after-change checks; not for requesting indexing or changing production.
---


# Verify a canonical and redirect


1. Write down the old URL, expected final URL, and intended indexing policy before testing. Sample explicit variants only: scheme, approved host alias, slash, and an example query if its handling matters.
2. Request each authorized test URL with a read-only GET and automatic redirects disabled. Resolve and validate each Location against the approved scheme, origin, and scope before making the next request. Record blocked hops without opening them. For allowed hops, record statuses in order, effective URL, and whether required query parameters survived. A homepage redirect is not success for a specific page.
3. On the final HTML inspect the canonical and indexability directives. Resolve a relative canonical against the document base. Compare HTML canonical, any HTTP canonical header, and intended target. Evaluate page-specific robots and HTTP X-Robots-Tag separately; a canonical is not a redirect or a guarantee of indexing.
4. If the results disagree, separate what the server returned from the browser view or a search engine's reported choice. Only use search-console records when authorized. Don't request indexing or add a new redirect as part of this verification.
5. Report rows as source → observed result → intended result, with checked time and the first actionable mismatch. Cache differences and old search-engine records are evidence to investigate, not proof of a completed migration.


## Worked case
The old /guide redirects to /docs/guide, but the final HTML canonical points to /docs/. Record a successful routing hop and a canonical mismatch; don't call the migration complete. Check the matching internal links and sitemap only if they are in scope.


## Follow only approved redirect destinations


Before any redirect probe, require a public HTTP(S) entry URL within the authorized scope. Use anonymous, credential-free requests and disable automatic redirects. At each 3xx, resolve Location relative to the current URL, then check its scheme, exact origin (including the port), and scope against the approved destinations before issuing a request. Record a blocked hop without fetching it. Do not include sensitive query strings in the report. Stop on a loop, missing Location, or a documented hop limit.


						176 text ---
						177 text name: verify-canonical-redirect
						178 text description: Verify redirect and canonical signals for an intended public URL migration or duplicate page. Use for read-only after-change checks; not for requesting indexing or changing production.
						179 text ---
