---
name: "keyword-cluster-pillar-plan"
description: "Group a keyword set into pillar and cluster pages by SERP overlap and intent, map clusters to existing or new URLs, and flag cannibalisation, for any market (US, AU, UK, CA) and industry."
---

# Keyword Clustering → Pillar & Cluster Plan

Turns a raw keyword list (or a seed topic) into a site architecture: which keywords share one page, which page is the pillar, which become clusters, and which existing URLs already own them. Use it before a content calendar or a site restructure.

## Market and industry setup (do this first)
Ask, or infer from the domain or brief, which market(s) and industry the work is for. Don't assume a country.

| | US | AU | UK | CA |
|---|---|---|---|---|
| Spelling | US English | Australian English | British English | Canadian English (colour, centre, -ize, cheque); fr-CA for Quebec |
| Semrush / SE Ranking database | us | au | uk | ca |
| Currency / dates | USD, MM/DD/YYYY | AUD, DD/MM/YYYY | GBP, DD/MM/YYYY | CAD, write dates out in full |
| Location terms | state, ZIP code | state/territory, postcode | county/city, postcode | province/territory, postal code |

Keyword phrasing differs by market (attorney/lawyer/solicitor, closet/wardrobe, faucet/tap, gas/petrol, realtor/real estate agent/estate agent). Research each market in its own database; never reuse one market's volumes for another. If a client file exists in memory, read it first.

## Inputs
1. Domain, market(s), industry, business model (local service, multi-location, ecommerce, SaaS/B2B, publisher)
2. Keyword list (CSV/paste), or a seed topic to expand
3. Optional: Search Console export, crawl export, existing sitemap

## Step 1 — Build and clean the keyword set
- Expand seeds with Semrush keyword_research (or SE Ranking) in the right database: related, questions, broad match. Target 100–1,000 keywords.
- Pull volume, KD, intent, CPC, SERP features.
- Remove junk: competitor brand terms (unless doing comparison pages), irrelevant locations, services the client doesn't offer, zero-relevance modifiers.
- Normalise: lower-case, dedupe close variants and plurals.

## Step 2 — Cluster by SERP overlap
- For each keyword, get the top-10 organic URLs (Semrush SERP data, or web search for a sample).
- Two keywords belong together when they share ≥3 of the same top-10 URLs (use ≥4 for strict clustering in competitive niches). Write this in code; don't eyeball it.
- If SERP data is limited, fall back to semantic plus intent grouping and label the cluster "unverified".
- Split clusters where intent differs (informational guide vs commercial service vs transactional product vs local "near me"), even if the topic is the same.

## Step 3 — Assign roles
- **Pillar**: broadest commercial or informational head topic. Usually a service, category or hub page.
- **Cluster**: specific subtopics, questions, comparisons, costs and use-cases that link up to the pillar.
- **Local variants** (service-area businesses): city or suburb pages only where there is real local demand and unique content. Avoid doorway pages.
- **Parent keyword** per cluster = highest volume with the best intent fit.

## Step 4 — Map to URLs
- Match each cluster to an existing URL using GSC queries, Semrush organic positions, or a crawl.
- Status: Exists and ranks · Exists, underperforming · Missing (create) · Cannibalised (2+ URLs splitting the cluster).
- For cannibalisation, recommend the winning URL and hand off to the keep/refresh/merge/remove skill.

## Step 5 — Prioritise
Score each cluster: total volume × business value (1–3) ÷ difficulty band, adjusted for intent (commercial > informational for lead-gen). Mark quick wins (existing URL ranking 8–20).

## Output
A Sheets artifact (or .xlsx if asked) with tabs:
1. **Clusters**: cluster ID, pillar/cluster, parent keyword, all keywords, total volume, avg KD, intent, target URL, status, priority
2. **Keywords**: every keyword with volume, KD, intent, cluster ID
3. **Architecture**: pillar → cluster tree with internal-link directions
4. **Actions**: create, update, merge and redirect list, with priority
Then a short summary in the reply: number of clusters, top 5 opportunities, cannibalisation found.

## Rules
- One primary intent per URL.
- Don't create pages for keywords the business can't serve.
- State the database and date the data was pulled.