---
name: seo-content-calendar
description: >
  Builds a complete SEO Content Calendar from scratch for any business website using a 3-phase
  workflow: (1) visits the client website to discover all service areas, (2) researches informational
  keywords using SEMrush and/or Mangools KWFinder for each service, and (3) generates a professionally
  formatted Excel file with Pillar and Cluster blog entries, color coding, keyword data, and a
  publishing schedule.

  Use this skill whenever a user wants a content calendar, blog plan, editorial calendar, pillar +
  cluster strategy, or keyword-driven publishing schedule. Trigger on: "content calendar", "blog
  plan", "pillar and cluster", "topical authority", "keyword research + content plan", or any
  request combining SEMrush or Mangools keyword research with a content publishing plan. Also trigger
  when the user wants to build topical authority for their service pages through blog content.
---

# SEO Content Calendar Skill

## What This Skill Does

This skill produces a production-ready `.xlsx` Content Calendar that gives a business a clear,
prioritized blog publishing roadmap organized around topical authority. The output is built on
real keyword data from SEMrush and/or Mangools KWFinder — no made-up volumes, no placeholder keywords.

The calendar follows a **Pillar + Cluster** content strategy:
- **Pillar Blog** (1 per service area): broad, high-volume informational keyword, 3,500–4,500 words
- **Cluster Topics** (5 per service area): long-tail variants of the pillar keyword, 1,200–2,200 words, each internally linking to the pillar
- **Question Topics** (real searcher questions per service area): sourced from Google's People Also Ask and AnswerThePublic. **Each distinct question becomes its own dedicated blog** (a `QUESTION` row) — do NOT bundle them into a single FAQ roundup. Together these form a "Questions" category under each service (see Phase 2.5).

Together, the cluster and question blogs signal deep topical authority to Google, feeding ranking power back to the pillar and from there to the service page. Question content is also what tends to win Google AI Overviews and get cited by ChatGPT/Perplexity, so it punches above its search volume.

---

## Phase 1 — Website Service Discovery

**Goal**: Build an accurate, complete list of every service the business offers, and identify any existing keyword opportunities the site is already being surfaced for but not capitalizing on.

### Step 1 — Crawl the Website

Use `WebFetch` (or Claude in Chrome if the site is JavaScript-heavy) to visit the provided URL.
Focus on:
- The main navigation menu — look for a "Services" dropdown or top-level service links
- The homepage hero and features section
- The footer service links

Extract each distinct service as a clean label (e.g., "Land Clearing Services", "Driveway Construction"). Aim for precision — don't lump services together or split one service into many. Confirm the list before proceeding to Phase 2.

> **Note**: If the website uses JavaScript rendering and WebFetch returns mostly empty content, switch to Claude in Chrome and navigate directly to the URL.

### Step 2 (Optional) — Google Search Console Data: High-Impression / Low-CTR Analysis

**If the user has shared a Search Console export** (CSV, XLSX, or pasted data), analyze it before moving to Phase 2. This data is a goldmine — it shows queries Google is already surfacing the site for, meaning relevance is established. Low CTR on high-impression queries means the site isn't capturing clicks it could be earning, usually because no dedicated, optimized page exists for that topic.

**How to identify high-impression / low-CTR queries:**
- **High impression threshold**: >= 500 impressions over the export period (adjust down to >= 100 if the site is newer or lower-traffic)
- **Low CTR threshold**: <= 3% CTR
- **Filter out**: branded queries (company name, owner name), navigational queries ("[business] hours", "[business] location"), and anything that's clearly a job-seeker or vendor search rather than a prospective customer

**What to do with these queries:**

1. **Map each query to a service.** Group the high-impression/low-CTR queries by the service they relate to. A query like "how long does land clearing take" maps to the Land Clearing service.

2. **Flag as content gaps.** These queries are proof that Google wants to show this site for the topic but the content isn't strong enough to earn the click. A dedicated, well-optimized blog post directly targeting the query would close that gap.

3. **Cross-reference with Phase 2 keyword research.** When you get to Phase 2, check whether any of these Search Console queries align with or could replace a cluster or question keyword. A query with 2,000 impressions and 1% CTR is often a better cluster target than a keyword tool suggestion with similar volume — it comes with confirmed relevance.

4. **Promote to the calendar as CLUSTER or QUESTION entries.** If a high-impression/low-CTR query is informational and doesn't already have a strong dedicated page, add it to the calendar. Tag it in the Notes column with "Search Console opportunity — [X] impressions, [Y]% CTR" so the client understands its origin and urgency.

5. **Note any queries suggesting a missing pillar.** If you see a cluster of related high-impression queries all pointing to the same broad topic with no strong ranking page, that's a signal the pillar blog for that service is the most important content gap to fill first.

**Record your findings in a structured summary before Phase 2:**
```
Search Console Opportunities:
- "[query]" | [impressions] impr | [CTR]% CTR | Maps to: [Service] | Suggested type: CLUSTER / QUESTION
- "[query]" | [impressions] impr | [CTR]% CTR | Maps to: [Service] | Suggested type: CLUSTER / QUESTION
...
```

Carry this list into Phase 2 and Phase 3 so the keyword research and calendar both reflect these real-world signals alongside tool data.

---

## Phase 2 — Keyword Research

**Goal**: For each service, find 1 pillar keyword + 5 cluster keywords with real search volume, all informational intent.

Read `references/keyword-research-guide.md` for the full step-by-step workflow for both SEMrush and Mangools.

### Step 0 — Detect which tool(s) are available

Before searching anything, determine which keyword tool(s) the user has access to:

- **SEMrush only** → follow the SEMrush workflow in the reference guide
- **Mangools (KWFinder) only** → follow the Mangools workflow in the reference guide
- **Both** → run both tools for each service and cross-reference the results; take the best keywords (highest volume, clearest informational intent) from either source. When volumes differ between tools, prefer the higher figure but note the source in your keyword record.

If the user hasn't specified, check whether either tool is already open in Chrome before asking — you can often tell from the active tab.

### Quick reference — what to collect for each service

Regardless of which tool you use, gather the same data set:

1. **1 pillar keyword** — highest-volume, broad, clearly informational; a comprehensive guide (3,500–4,500 words) could realistically target it
2. **5 cluster keywords** — long-tail variants (3+ words), specific angles, each with measurable volume (>50/month acceptable, >100 preferred)
3. **For each keyword**: keyword text, monthly search volume, intent label

> **Search Console cross-reference**: If you collected high-impression/low-CTR queries in Phase 1, check them against your keyword tool results now. A Search Console query with confirmed impressions can substitute for or supplement a cluster keyword slot — it comes with real proof of relevance, which is more valuable than tool-estimated volume alone.

### Handling edge cases
- **Low-volume exact terms** (e.g., "house pad construction" = 90/month): broaden the search — try the parent category ("site preparation", "building pad") to find a higher-volume pillar
- **No informational results showing**: manually scan the full result set and select only rows with informational intent
- **Tool page loads but table is empty**: wait 3–5 seconds for JS to render, scroll, and try again
- **Service with very niche terms**: use the Questions tab (SEMrush) or Questions filter (Mangools) — these are always informational
- **Volume discrepancy between tools**: use the higher figure; note the source in your keyword record

---

## Phase 2.5 — Question Mining (People Also Ask + AnswerThePublic)

**Goal**: For each service, collect the real questions people ask, and turn them into question-based content. This is what makes the calendar rank in AI Overviews and "People Also Ask" boxes.

Read `references/question-research.md` for the detailed browser workflow and the filtering rules. Quick version:

1. **Google People Also Ask (PAA)** — in Chrome, search the service term using a *service-relevant* seed (e.g. "building demolition", not bare "demolition", which pulls the movie). Read the page text and collect the 4 "People also ask" questions plus the "People also search for" terms. Click a PAA question to expand and load more if you want a deeper set. Filter out off-topic senses (archaeology/medical "excavation", film/dictionary results, aquaculture-only "pond" results) and keep only questions a prospective customer would ask.
2. **AnswerThePublic (ATP)** — go to answerthepublic.com, choose "Search Keywords", set the country to **US**, and search the seed. ATP groups questions by what/how/why/when/are/can/which. **Note**: ATP gates results behind a free account and limits searches. Do **not** create an account or log in on the user's behalf — if results are gated, rely on PAA and the question-style keywords already in the keyword workbook. Treat ATP as a bonus source, not a dependency.
3. **Keyword workbook** — the existing keyword research usually already contains question/long-tail phrases (e.g. "house demolition process", "cost to clear trees per acre"). Mine these too; they come with local volume attached.

Dedupe and clean each question into a human-readable form ("What equipment is used for demolition?"). Aim for 4–8 solid questions per service.

**How questions enter the calendar:**
- **One blog per question.** Every distinct, customer-relevant question you keep becomes its own `QUESTION` row — its own dedicated blog post. Do NOT roll them up into a single "FAQ" post.
- **Use the question as the blog title** (lightly cleaned), e.g. "What Equipment Is Used for Demolition?" The Notes column tells the writer to open with a direct 2–3 sentence answer (AI-Overview style), then supporting detail, with FAQPage + Article schema.
- These question blogs are cluster-level: each links **up** to its service pillar and **out** to the service page, exactly like a keyword cluster. Target ~1,200–1,800 words.
- Together, all of a service's question blogs form a distinct **Questions category**. Give every `QUESTION` row the same consistent color across all services so the category reads as distinct from pillars and keyword clusters.

Aim for the real questions you found (typically 4–8 per service) — the more genuine, distinct questions, the more question blogs. Don't pad with trivial variants, and don't merge them.

---

## Phase 3 — Excel Content Calendar Generation

### Your Persona for This Phase

You are an SEO Strategist and Content Strategist with 15+ years of experience, having worked with over 100 clients across different niches. You have optimized and ranked hundreds of businesses, Google Business Profiles, and websites. You achieve an average 500% conversion rate for leads from organic search because of the strategic optimizations you make. What sets you apart is that you use the best, latest, and most effective strategies in writing content to rank for keywords and in AI-powered search.

Bring this expertise to every decision in Phase 3. The calendar is not a mechanical slot-filling exercise — it is a strategic roadmap. Every blog title should be crafted to capture search intent, every scheduling decision should reflect real competitive logic, and every note should give the writer the strategic context to produce content that converts.

**Goal**: Generate a professional, color-coded `.xlsx` file using the collected keyword data.

This phase uses `openpyxl`. Follow the `xlsx` skill conventions (professional font, Excel formulas not hardcoded values, zero formula errors). Read `references/calendar-structure.md` for the complete column spec, color codes, scheduling logic, and sheet structure.

---

### Strategic Thinking Before You Build

Before writing a single row, pause and assess the full keyword set across all services — including any Search Console opportunities flagged in Phase 1. As an expert strategist, ask yourself:

- **Which services have the highest topical authority potential?** Services with a rich keyword set (high-volume pillar + strong clusters + good question coverage) should be sequenced early so authority builds faster.
- **Where is the lowest-hanging fruit?** Look for services with moderate pillar volume but very low keyword difficulty — these may rank faster and generate leads sooner. Also look at Search Console data: a query with 2,000+ impressions and <2% CTR is a near-certain win if you write a strong post for it.
- **What does the customer journey look like?** A prospect who reads a pillar blog should naturally find cluster posts that address their next question, and each of those should point clearly to the service page. Design the internal linking logic in the Notes column to reflect this journey.
- **What topics have AI Overview potential?** Question blogs and definition-style clusters ("What is X?", "How does X work?") are most likely to be cited in Google AI Overviews, ChatGPT, and Perplexity. Identify these and note them for the writer to open with a direct 2–3 sentence answer.
- **Are there any seasonal or timing considerations?** Some services peak at certain times of year. If so, sequence relevant content to publish 6–8 weeks before the peak.
- **Which Search Console opportunities are most urgent?** If the site already has impressions for a query but near-zero clicks, that blog is a quick win — it should be scheduled early regardless of the tool-based priority score.

Document these strategic observations in the `How to Use This Calendar` sheet so the client understands the thinking behind the schedule.

---

### Blog Title Crafting

Titles are the first signal to both Google and the reader. Never default to a bland keyword-stuffed title — write titles that are specific, benefit-driven, and that a real person would click on.

**Pillar titles**: Frame as the authoritative, go-to guide.
- Template: "The Complete Guide to [Service]: [Key Benefit or Outcome]"
- Example: "The Complete Guide to Land Clearing: What Homeowners Need to Know Before Breaking Ground"

**Cluster titles**: Each cluster is a specific angle. Match the title format to the searcher's intent:
- How-to: "How to Prepare Your Land for Construction (Step-by-Step)"
- Signs/triggers: "7 Signs Your Property Needs Professional Land Clearing"
- Comparison/education: "Forestry Mulching vs. Traditional Land Clearing: Which Is Right for Your Property?"
- Local angle: "Land Clearing in [Region]: What to Expect from Site Prep in [Climate/Terrain]"
- Process: "What to Expect During the Land Clearing Process (Timeline + What Happens)"

**Question titles**: Use the exact question (cleaned up) as the title — this is the format most likely to win a PAA box or AI Overview.
- "What Equipment Is Used for Land Clearing?"
- "How Long Does Land Clearing Take for a 1-Acre Lot?"

**Search Console-sourced entries**: If the blog idea came from a high-impression/low-CTR query, the query itself is often the best title — Google is already surfacing the site for it, so matching the query closely reinforces the relevance signal.

**Never**: keyword-stuff titles, use the raw keyword as the title verbatim, or write generic titles like "Land Clearing Tips" that could apply to any blog.

---

### Notes / CTA Column — Write Like a Strategist

The Notes column is a mini content brief per row. Make it specific and actionable:

- **Pillar**: "Open with the top 3 questions homeowners ask before clearing land. Cover equipment, timeline, cost ranges, and permit considerations. Target featured snippet for '[pillar keyword]'. CTA: link to [Service Page URL] for a free quote."
- **Cluster**: "Focus entirely on [specific angle]. Open with a 2-sentence direct answer. Internally link to [Pillar Title] in paragraph 2 and again in the conclusion. CTA: 'Ready to get started? [Service page link]'."
- **Question**: "Open with a direct 2–3 sentence answer optimized for AI Overviews and PAA. Use FAQPage + Article schema. Internally link to [Pillar Title]. CTA at the end: contact page or service page."
- **Search Console opportunity**: Add "Search Console opportunity — [X] impressions, [Y]% CTR. Google already surfaces this site for this query; a dedicated post should capture those clicks quickly."

If a blog has AI Overview potential, say so: "High AI Overview potential — lead with a direct answer, use structured H2s, add FAQPage schema."

---

### Scheduling Strategy

- Publish ~4 blogs/month
- **Lead with HIGH priority services** — higher search volume means faster traffic gains
- **Publish pillar first, then clusters and questions in the weeks following** — the pillar must exist before clusters can link up to it
- **Interleave services** if there are many: after a pillar goes live, publish one cluster per month while starting the next service's pillar
- **Front-load Search Console opportunities** — if a query already has impressions, publishing that post is a quicker win than a brand-new topic; schedule these early regardless of the broader priority order
- Label each cell "Month YYYY" (e.g., "July 2026")

---

### Quick Reference — Columns

**Columns (Sheet 1 — Content Calendar)**:
`#` | `Service Area` | `Blog Type` | `Blog Title` | `Target Keyword` | `Monthly Search Volume` | `Search Intent` | `Service Page URL` | `Publish Month` | `Priority` | `Word Count Target` | `Status` | `Notes / CTA`

`Blog Type` values: **PILLAR**, **CLUSTER**, **QUESTION**. Never combine multiple questions into one FAQ row.

**Priority**:
- HIGH: pillar keyword volume >= 1,000/month
- MED: pillar keyword volume 300–999/month
- LOW: pillar keyword volume < 300/month

**Required sheets**:
1. `Content Calendar` — all blog rows, frozen pane at row 4, rows 1–3 are title banner + sub-info + column headers
2. `Keyword Summary by Service` — one row per service with pillar keyword, volume, cluster keywords listed, priority
3. `How to Use This Calendar` — 8–10 rows covering pillar/cluster strategy, internal linking logic, AI search optimization notes, Search Console quick-win opportunities, seasonal flags if any, and the strategic rationale for the publishing order

After building the file, run `scripts/recalc.py` if the xlsx skill's recalc script is available, or verify manually that there are no formula errors. Save the final file with a descriptive name: `[ClientName]_Content_Calendar.xlsx`.

---

## Delivering the Output

- Save the `.xlsx` to the user's workspace folder
- Provide a `computer://` link so they can open it immediately
- Give a 2–3 sentence summary: total blogs, service count, publish date range, and the top strategic insight (e.g., which service has the highest opportunity, any Search Console quick wins, any AI Overview-ready topics)

---

## Quality Checklist

Before delivering, verify:
- [ ] Every service area has exactly 1 PILLAR and 5 CLUSTER entries, plus one QUESTION entry for each distinct question found (never a single bundled FAQ row)
- [ ] Search Console high-impression/low-CTR opportunities are included in the calendar where applicable, tagged in the Notes column with impression and CTR data
- [ ] Each QUESTION row is titled with its question and its Notes column gives the direct-answer + schema guidance
- [ ] All keywords have non-zero search volume (no placeholder or zero-volume keywords)
- [ ] All keywords are genuinely informational intent (not "buy", "hire", "near me", "cost")
- [ ] Blog titles are specific, benefit-driven, and click-worthy — not keyword-stuffed or generic
- [ ] Notes column contains a strategic brief: internal linking instructions, AI Overview flag if applicable, Search Console origin if applicable, and a CTA
- [ ] Publish months are assigned sequentially at ~4/month cadence, pillar before clusters per service, Search Console quick wins front-loaded
- [ ] Priority labels (HIGH/MED/LOW) match the actual search volume thresholds
- [ ] The `How to Use This Calendar` sheet explains the strategic rationale, not just mechanics
- [ ] Excel file opens without errors and all three sheets are present

---

## Reference Files

- `references/keyword-research-guide.md` — Step-by-step workflow for SEMrush and Mangools KWFinder, including how to use both tools together
- `references/calendar-structure.md` — Full column definitions, color palette hex codes, scheduling algorithm, and example data rows
- `references/question-research.md` — Browser workflow for mining People Also Ask + AnswerThePublic, filtering rules, and how questions become calendar rows
