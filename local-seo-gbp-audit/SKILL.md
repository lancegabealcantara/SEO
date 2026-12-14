---
name: "local-seo-gbp-audit"
description: "Audit local SEO and Google Business Profile for single or multi-location businesses in the US, AU, UK or CA: GBP completeness, reviews, citations and NAP, local pages, map-pack rank and a prioritised fix plan."
---

# Local SEO & Google Business Profile Audit

For any business that wins customers locally: trades, home services, legal, medical, dental, cosmetic, hospitality, retail, real estate, multi-location franchises.

## Market and industry setup (do this first)
Confirm the country, the locations or service areas, and the industry. Use the market's spelling, currency and address format (US: state + ZIP; AU: suburb, state + postcode; UK: town, county + postcode; CA: city, province + postal code). For Quebec locations, check French-language listings and content. If a client file exists in memory, read it first.

## Inputs
1. Business name, website, each location's address/phone or service area
2. Primary services, top 3–5 local competitors (or find them)
3. GBP access or the public Maps listing URL; review platforms used

## Step 1 — Google Business Profile
Check and score each item: Pass / Improve / Fail.
- Business name matches real-world signage (no keyword stuffing; flag competitors that stuff, since that can be reported)
- Primary category is the most specific fit; secondary categories cover every core service. Compare with the top map-pack competitors' categories.
- Address vs service-area setup is correct for the business type (hide the address for service-area businesses)
- Hours, holiday hours, phone (local number preferred), website URL with UTM tracking
- Services and products lists complete, with descriptions
- Description: clear, no URLs or promos, mentions core services and area
- Photos: recent, real (exterior, interior, team, work); logo and cover set
- Posts/updates activity, attributes (e.g. accessibility, women-led, online appointments)
- Booking or messaging links where relevant
- Apple Business Connect and Bing Places profiles exist and match

## Step 2 — Reviews
- Count, average rating, monthly review rate over the last 6 months, owner response rate and tone, vs competitors
- Keyword and service mentions in reviews
- Compliance: no review gating, incentives or fake reviews. Relevant rules include the US FTC rule on fake reviews, AU ACCC guidance, UK DMCC Act 2024 fake-review bans, and CA Competition Bureau guidance. Health providers have extra limits (e.g. AU AHPRA bans testimonials in advertising for regulated health services; US HIPAA limits what replies may disclose).
- Recommend a compliant review request process

## Step 3 — Citations and NAP consistency
Check that name, address and phone are identical across the site, GBP and key directories:
- **US**: Yelp, BBB, Apple, Bing, Facebook, Nextdoor, Angi; industry examples are Avvo/Justia (legal), Healthgrades/Zocdoc (medical), Houzz (home)
- **AU**: Yellow Pages, True Local, Hotfrog, Apple, Bing, Facebook, Word of Mouth, hipages/ServiceSeeking (trades), HealthEngine/HotDoc (health)
- **UK**: Yell, Thomson Local, Apple, Bing, Facebook, Trustpilot, Checkatrade/TrustATrader/Rated People (trades), Doctify (health), Law Society Find a Solicitor (legal)
- **CA**: Yellow Pages Canada, Canada411, BBB, Yelp, Apple, Bing, HomeStars (home), RateMDs (health)
Flag duplicates, old addresses, wrong phones and missing high-value listings.

## Step 4 — Website local signals
- Location or service-area pages: unique content, local proof (projects, team, reviews, photos), embedded map, NAP, directions. Flag thin doorway pages.
- LocalBusiness schema (most specific subtype) per location, matching GBP. Hand off detailed work to schema-markup-generator.
- Title tags and H1s include service + location naturally; click-to-call on mobile
- Internal links from service pages to location pages

## Step 5 — Map-pack visibility
- Use Semrush local_presence or position_tracking (local) if available; otherwise run sample searches for 5–10 "[service] [location]" and "near me" terms, noting the search point.
- Record map-pack position per keyword vs competitors. Geo-grid if the tool supports it.
- Identify the gap drivers: category, reviews, proximity, relevance, website authority.

## Output
A Docs report (unbranded unless an agency is named), or .xlsx if asked:
1. Scorecard by section (GBP, Reviews, Citations, Website, Visibility) with a 0–100 score each, weighted 30/25/15/15/15
2. Competitor comparison table (categories, reviews, rating, review rate, photos, map position)
3. Issue list: issue · location · severity · fix · owner
4. 30/60/90-day action plan
Compute the scores in code.

## Rules
- Never suggest fake addresses, virtual offices to game proximity, or keyword-stuffed names.
- Treat ranking data as a snapshot: state the date, device and search location.