---
name: "seo-aeo-geo-content-brief"
description: "Build a writer-ready SEO + AEO + GEO content brief for a topic or keyword, for any market (US, AU, UK, CA) and industry: SERP and competitor teardown, question mining, answer blocks, entities, internal links and AI-citation angle."
---

# SEO + AEO + GEO Content Brief

Produces a brief a writer can work from without further research. It is designed so the finished article ranks in classic search, wins answer features (featured snippets, People Also Ask, AI Overviews) and is easy for generative engines (ChatGPT, Perplexity, Gemini, Copilot, Claude) to quote and cite.

## Market and industry setup (do this first)
Ask, or infer from the domain or brief, which market(s) and industry the brief is for. Don't assume a country.

| | US | AU | UK | CA |
|---|---|---|---|---|
| Spelling | US English | Australian English | British English | Canadian English (colour, centre, -ize, cheque); fr-CA for Quebec |
| Semrush / SE Ranking database | us | au | uk | ca |
| Currency / dates | USD, MM/DD/YYYY | AUD, DD/MM/YYYY | GBP, DD/MM/YYYY | CAD, write dates out in full |
| Location terms | state, ZIP code | state/territory, postcode | county/city, postcode | province/territory, postal code |
| Consumer/ad regulator | FTC | ACCC | CMA, ASA (CAP Code) | Competition Bureau |

Use the market's own terms (attorney/lawyer/solicitor, closet/wardrobe, realtor/estate agent).

For YMYL industries, check the sector's advertising rules in that market before recommending claims:
- **Legal**: US state bar rules; AU state law societies and Uniform Law; UK SRA; CA provincial law societies
- **Health, dental, cosmetic**: US FTC/FDA and HIPAA for patient stories; AU AHPRA advertising guidelines and TGA (no testimonials for regulated health services); UK ASA/CAP, GMC, CQC; CA provincial regulatory colleges, Health Canada
- **Finance, insurance**: US SEC/FINRA/CFPB; AU ASIC; UK FCA; CA provincial regulators

For other industries (trades and home services, ecommerce, SaaS/B2B, industrial, hospitality, real estate, staffing, nonprofit), match the examples and proof to the sector and include trust signals buyers check there (licences, trade bodies, certifications, warranties). Deliver unbranded unless an agency or brand is named.

## Inputs to collect (ask only for what is missing)
1. Client domain and the page or service the article supports
2. Topic or seed keyword
3. Target market(s) (US, AU, UK, CA or other) and industry
4. Audience and funnel stage (informational, commercial, transactional)
5. Any client writing instructions, brand voice or banned claims
6. Word-count range or format constraints, if any

If a client file exists in memory (e.g. /areas/<client>.md), read it first for voice, audience and past decisions.

## Step 1 — Keyword and intent research
- Use the Semrush connector (keyword_research, organic_research) or SE Ranking if connected, in the target market's database. For multi-market briefs, pull each market separately and note keyword and phrasing differences. If neither is available, use web search and state that volumes are unavailable.
- Capture: primary keyword, 5–10 secondary/semantic variants, volume, KD, intent, SERP features present.
- Mine questions: PAA, "how / what / why / cost / vs / best / near me" variants, Reddit/Quora phrasing, and the conversational prompts a person would type into ChatGPT.
- Decide the single dominant intent. If the SERP mixes intents, say which one the page will serve and why.

## Step 2 — SERP and competitor teardown
Fetch the top 5–8 organic results (and any AI Overview citations you can see). For each, record:
- Page type (guide, listicle, service page, tool, comparison)
- Heading outline (H2/H3 only, summarised — do not copy text)
- Word count estimate, freshness date, author/E-E-A-T signals
- Schema types used
- What it does well, and the gap it leaves

Summarise the content gap in 3–5 bullets: what no competitor answers well, what first-hand expertise the client can add.

## Step 3 — AEO / GEO angle
- **Answer-first block**: draft a 40–60 word direct answer to the primary question that can stand alone as a snippet.
- **Citable passages**: identify 3–5 questions that should each get a self-contained passage (roughly 120–170 words) with a clear claim, a specific fact or number, and a source.
- **Entities**: list the people, brands, standards, places and concepts the article must name explicitly (generative engines match on entities, not just keywords).
- **Original value**: specify the proprietary input that makes the piece citable — client data, case example, pricing range, process photos, expert quote, local regulation reference.
- **Freshness**: note anything that must carry a date or be reviewed periodically.

## Step 4 — Outline
- H1 and SEO title (≤60 chars) + meta description (≤155 chars)
- H2/H3 outline with, per section: purpose, key points, the question it answers, target keyword(s), and suggested format (paragraph, table, steps, checklist)
- Where a table, comparison or step list will beat prose, say so
- FAQ section: 4–8 questions taken from Step 1 (only those not already answered in the body)

## Step 5 — Internal and external links
- 3–6 internal links: target URL, suggested anchor, where in the outline it sits. Find these with site: search or a crawl export.
- Link from: 1–3 existing pages that should link to the new article.
- 2–4 authoritative external sources to cite (government, standards bodies, peer-reviewed, industry associations), from the target market wherever possible (e.g. a US federal or state agency, an AU government or Standards Australia source, UK GOV.UK or BSI, CA Government of Canada or a provincial body).

## Step 6 — Schema and on-page
- Recommended schema: Article/BlogPosting with author (Person) and publisher (Organization); add FAQPage only as structured content (Google limits FAQ rich results), BreadcrumbList, and any type that fits (Service, Product, HowTo content without expecting a rich result).
- Author/reviewer requirement and credentials to show.
- Image ideas with alt-text guidance.

## Output format
Deliver as a Docs artifact (or Word if asked) with these sections:
1. Snapshot table — keyword, volume, KD, intent, target URL, word range, funnel stage
2. Search intent and angle (2–3 sentences)
3. Competitor teardown table + content gap
4. Answer-first block (draft)
5. Outline with section notes
6. Questions to answer / FAQ
7. Entities and must-include facts
8. Internal and external links
9. Schema and on-page specs
10. Writer checklist (voice, banned claims, regulatory flags for the market and industry, E-E-A-T proof, sources, market spelling, currency and terminology)

## Rules
- Never copy competitor text; summarise structure only.
- Never invent statistics. Every number in the brief needs a source or a note "client to supply".
- Prefer expert, value-add angles over thin keyword-chasing; if the keyword is better served by an existing page, say so and recommend updating that page instead.
- Flag cannibalisation risk if the client already ranks for the primary keyword with another URL.