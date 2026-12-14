---
name: "ai-search-visibility-tracker"
description: "Measure and improve a brand's visibility in AI answers (ChatGPT, Perplexity, Gemini, Copilot, Google AI Overviews) for any market (US, AU, UK, CA) and industry: prompt panel, share of voice, citations, crawler access, llms.txt and citability fixes."
---

# AI Search Visibility Tracker

Answers "how often do AI engines mention or cite us vs competitors, and what do we fix?" This complements a GEO page audit: it is brand- and prompt-level, and repeatable monthly.

## Market and industry setup (do this first)
Confirm the market(s) and industry. Write the deliverable in that market's English (US, Australian, British or Canadian; fr-CA prompts for Quebec audiences), with local currency and place names. Run each market as its own panel: AI answers differ by location, so record the country or city the prompts were run from (VPN or location setting where possible). If a client file exists in memory, read it first. Deliver unbranded unless an agency or brand is named.

The third-party sources AI engines cite differ by market and industry. Check the relevant ones:
- **Directories and reviews**: US Yelp, BBB, Angi; AU Yellow Pages, True Local, ProductReview.com.au, hipages; UK Yell, Trustpilot, Checkatrade, Which?; CA Yellow Pages Canada, HomeStars, BBB
- **Industry examples**: legal (Avvo, Justia, Law Society directories), health (Healthgrades, HealthEngine, Doctify, RateMDs), SaaS (G2, Capterra), ecommerce (marketplaces, review sites), B2B (Clutch, industry associations), staffing (Clutch, GoodFirms)
- **Community and media**: Reddit, YouTube, Wikipedia/Wikidata, LinkedIn, local news, trade press

## Inputs
1. Brand name, domain, and 3–5 competitors
2. Market/location (country, city if local)
3. Core services/products and the buyer questions behind them
4. Previous baseline, if this is a repeat run

## Step 1 — Build the prompt panel (20–40 prompts)
Mix prompt types, written the way real people ask:
- Category discovery: "best [service] in [city]", "who are the top [category] providers in [country]" (use local phrasing, e.g. lawyer vs attorney vs solicitor)
- Problem-led: "how do I fix / choose / compare…"
- Comparison: "[brand] vs [competitor]", "alternatives to [competitor]"
- Brand: "is [brand] any good", "[brand] reviews", "what does [brand] do"
- Cost/decision: "how much does [service] cost in [city]" (expect answers in local currency; flag wrong-market answers)
- YMYL sectors (health, legal, finance): also log whether answers repeat claims the market's regulator wouldn't allow, and any wrong credential or licence details
Tag each prompt with intent and funnel stage. Keep the panel fixed between runs so results are comparable.

## Step 2 — Collect results
Preferred data sources, in order:
1. Semrush AI/AIO prompt tracking (aio_prompt_tracking) or SE Ranking AI share-of-voice, if connected
2. Manual runs in each engine via browser (logged out / fresh session where possible), recording date and engine
3. Google AI Overviews: note whether one appears and which URLs it cites
For each prompt × engine record: brand mentioned (Y/N), position in answer, sentiment (positive/neutral/negative), cited URLs, which competitors appear, and any factual errors about the brand.
AI answers vary run to run — note this limitation and, for important prompts, run twice.

## Step 3 — Score
- **Mention rate** = prompts where brand appears ÷ total, per engine and overall
- **Share of voice** = brand mentions ÷ all tracked-brand mentions
- **Citation rate** = prompts citing a brand-owned URL ÷ total
- **Top cited third-party sources** (directories, Reddit, review sites, media, Wikipedia, YouTube) — these are where off-site work pays off
- **Accuracy issues** — wrong services, locations, prices or outdated info
Run the numbers in code, not by eye.

## Step 4 — Technical access check
- robots.txt rules for AI crawlers: GPTBot, OAI-SearchBot, ChatGPT-User, ClaudeBot, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, Google-Extended, Applebot-Extended, Bingbot, CCBot, Meta-ExternalAgent, Bytespider. Note Google AI Overviews use Googlebot; Google-Extended only controls Gemini training/grounding use.
- CDN/WAF bot blocking (e.g. Cloudflare AI-bot settings) — check headers or ask the client
- Key content rendered in server HTML (not only via JavaScript)
- llms.txt: present? accurate? If absent, draft one (site summary, key pages with one-line descriptions, contact/locations). Describe it as an emerging convention with uncertain uptake, not a ranking factor.
- Bing Webmaster Tools / IndexNow set up (Copilot and ChatGPT search lean on Bing's index)

## Step 5 — Citability and entity fixes
For the pages that should be cited but aren't:
- Add answer-first passages (direct 40–60 word answer, then a self-contained ~120–170 word explanation with a specific fact and source)
- Use clear headings phrased as questions, tables for comparisons, explicit dates and author credentials
- Strengthen entity consistency: same name, address, phone, description and sameAs links across site, Google Business Profile, LinkedIn, directories, Wikidata where eligible. For multi-country brands, keep a clear entity per market (local address, phone and page) linked to the parent organisation.
- Off-site: target the third-party sources AI engines cited in Step 3 (reviews, industry directories, media mentions, Reddit/community answers done transparently)
- Correct inaccuracies at their source pages

## Output
1. Sheet/xlsx: prompt panel with per-engine results and scores (keep as the baseline for next month)
2. Docs report: headline scores vs competitors, top cited sources, crawler/llms.txt findings, accuracy issues, prioritised action plan (Impact × Effort, owner, timeframe)
3. On repeat runs: month-on-month change table and what moved

## Rules
- Never fabricate AI answers; every recorded result needs an engine, date and method.
- Don't promise placement in AI answers — frame as improving likelihood.
- Keep client competitor data inside the client deliverable.