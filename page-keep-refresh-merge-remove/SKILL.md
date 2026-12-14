---
name: "page-keep-refresh-merge-remove"
description: "Decide whether a page (or list of pages) should be kept, refreshed, merged/redirected or removed, using Search Console, rankings, backlinks, conversions and content quality, then give the exact action plan."
---

# Keep / Refresh / Merge / Remove: Page Verdict

For content pruning, cannibalisation fixes, post-migration clean-ups and blog audits. Works on one URL or a batch, for any market (US, AU, UK, CA) and industry. Write in the client market's spelling. If a client file exists in memory, read it first.

## Inputs
1. URL(s), and the market they serve
2. Data, using whatever is available:
   - Search Console: last 12–16 months of clicks, impressions, CTR, position and queries
   - Semrush organic_research: ranking keywords and positions in the right database
   - Backlinks: referring domains (Semrush backlinks_research)
   - GA4 or CRM: sessions, conversions, assisted conversions
   - Crawl data: status, indexability, word count, inlinks, last modified
If a data source is missing, say so and lower the confidence of the verdict.

## Step 1 — Gather signals per URL
- Traffic trend (last 3 months vs the same period last year)
- Ranking keywords: count and best position; striking-distance terms (positions 8–20)
- Referring domains, and any notable ones
- Conversions or business value: does it support a service, product or sales stage?
- Content quality: accuracy, freshness, depth vs current top results, E-E-A-T, intent match
- Overlap: other URLs on the site ranking for the same queries (cannibalisation)
- YMYL risk: outdated medical, legal or financial info is high priority whatever the traffic

## Step 2 — Decision rules
Apply in order and record which rule fired.
1. **Remove (410 or noindex)**: no meaningful traffic in 12 months, no referring domains, no conversions, no business purpose, and nothing worth merging. Use 410 for dead content, noindex for pages users still need (e.g. internal-use pages).
2. **Merge + 301**: two or more URLs target the same intent. Keep the strongest URL (traffic, links, relevance), move any unique value into it, and 301 the others. Update internal links.
3. **Redirect only**: the page is obsolete (discontinued service or product, expired event) but has links or traffic. 301 to the closest relevant page, never blanket redirects to the homepage.
4. **Refresh**: right intent with decaying traffic, striking-distance rankings, or outdated facts, dates, prices or regulations. Specify what to update.
5. **Keep**: performing, accurate and intent-matched. Just monitor.

## Step 3 — Action spec
- **Refresh**: new title and meta, sections to add or cut, facts to update, answer-first block for AEO/GEO, internal links to add, schema, "last updated" date, author or reviewer.
- **Merge**: source → destination map, content to carry over, redirect rules, internal links to update.
- **Remove or redirect**: status code, redirect target, sitemap removal, internal links to clean up, and a GSC removal request only if the content is urgent or sensitive.

## Output
- Single URL: a verdict card covering verdict, confidence (High/Med/Low), the evidence table, the rule that fired, the action spec and how to measure success (e.g. clicks recovered in 8–12 weeks).
- Batch: a Sheets artifact (or .xlsx) with URL, market, clicks 12m, trend, keywords, referring domains, conversions, overlap URL, verdict, rule, action and priority, plus a short summary of counts per verdict.
Run the numbers in code.

## Rules
- Never delete pages with referring domains or conversions without a redirect.
- Check seasonality before calling a decline.
- Get client sign-off before removing anything: this skill recommends, it doesn't change the site.