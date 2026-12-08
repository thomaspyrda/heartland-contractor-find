# Search launch — November 21, 2026

## Indexing release — expanded December 8, 2026

The owner authorized releasing all local service pages after Search Console reported 55 indexed pages and an export of 880 noindex URLs. That export contained 878 local service pages, privacy and photo credits. The remaining initial-release URL was retaining walls in Clarinda; the owner requested its indexing separately.

The release now permits indexing for 1,076 canonical pages: eight core pages and four service pages in all 267 coverage communities. This adds 1,020 local pages to the initial 56-page release, including all 878 local URLs in the supplied export and other local routes not yet reported there. Privacy and photo credits remain noindex, as do 404s, API responses, operational JSON and alternate preview hosts.

Core pages: homepage, project types, concrete, masonry, hardscaping, retaining walls, service area and how it works. `content/indexing.json` is the explicit community release list; future coverage additions require updating this list deliberately.

All released towns have existing research records, town-named project discussion and permit guidance. Official resources are linked only for the 136 communities with previously verified destinations. The 131 other communities retain the explicit message that more local requirements information may need to be found before starting; a missing office link is not grounds to invent one or reject an inquiry. This release reviews existing built content and technical eligibility, not the current legal requirements or availability of every external source. Shared service explanations and project lists remain; eligibility is not a promise of unique content, Google indexing or ranking.

The sitemap is generated from exactly the same release policy as the HTML robots metadata. No noindex route is listed. CI rejects unknown policy routes, sitemap/noindex conflicts, duplicate sitemap URLs and omitted indexable routes. The retained environment override `INDEXING_ENABLED=false` can disable all indexing at build time for an emergency rollback. A production runtime setting alone does not rewrite static HTML.

## Cloudflare www redirect

The apex Worker custom domain does not automatically receive www requests. The existing proxied www record needs a zone redirect rule, configured in the domain's Rules / Redirect Rules area:

- Match expression: `(http.host eq "www.heartlandcontractorfind.com")`
- Dynamic target: `concat("https://heartlandcontractorfind.com", http.request.uri.path)`
- Status: 301
- Preserve query string: on

Verify both homepage and deep paths, HTTP and HTTPS, and query preservation. The application's separate permanent canonical redirect remains a second layer for requests that do reach its Worker. No other DNS records, nameservers or mail records need changing for this rule.

## Search Console

Use the Domain property `heartlandcontractorfind.com` under the owner's selected Google account. Verify the exact ownership TXT record returned by Search Console through Cloudflare DNS. Do not generate or guess a verification token. Submit `https://heartlandcontractorfind.com/sitemap.xml` after the new metadata and sitemap are live. Inspect the homepage and representative local pages to confirm live crawl eligibility; submitted/requested does not mean indexed. Track verification/submission outcomes separately from deployed source.

## Remaining checks

Cloudflare account access and Search Console ownership verification require live account state. Deployment checks certify the code release; they do not certify DNS changes or a successful sitemap submission. Record actual account outcomes in the conversation after completing those checks.

## December 8 release verification

Run `npm run check` before publishing. Verify the built sitemap contains all 1,076 eligible canonical routes and no noindex routes. Compare all 880 exported URLs: 878 local URLs must now permit indexing, while privacy and photo credits remain excluded. After deployment, check production robots metadata and the sitemap before asking Google to reprocess it. Search Console reports can lag; existing successful sitemap submission uses the same URL and does not require individual requests for every local page.
