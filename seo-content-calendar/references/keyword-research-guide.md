# Keyword Research Guide — SEMrush and Mangools KWFinder

## Purpose
This guide walks through finding informational keywords for each service area using SEMrush Keyword Magic Tool and/or Mangools KWFinder. The goal is the same regardless of tool: collect one broad "pillar" keyword and five long-tail "cluster" keywords per service, all with real US search volume and informational intent.

**Use whichever tool(s) the user has access to.** If both are available, run both and take the best keywords from either source — this gives you broader coverage and a useful cross-check on volume figures.

---

## Tool Selection

| Situation | Approach |
|-----------|----------|
| SEMrush only | Follow the SEMrush workflow below |
| Mangools only | Follow the Mangools workflow below |
| Both available | Run both for each service; use the keyword with higher volume or clearer informational intent |

When volumes differ between tools, prefer the higher figure and note the source (e.g., "1,600/mo [SEMrush]" or "1,200/mo [Mangools]").

---

## SEMrush Workflow

### 1. Open SEMrush Keyword Magic Tool
Navigate to: `https://www.semrush.com/analytics/keywordmagic/`

If not already logged in, the user needs to sign in. The tool requires an active SEMrush account.

### 2. Enter the Service Name
Type the core service term — the broadest natural phrasing a homeowner or buyer would use, not the business jargon.

Examples:
- "land clearing" (not "land clearing services")
- "excavation" (not "excavation contractor")
- "erosion control" (not "erosion control services")

Select **United States** as the database (or the client's target country). Click **Search**.

### 3. Apply the Informational Intent Filter
In the filter bar, click **Intent** and select **Informational** only. This removes transactional, navigational, and commercial investigation queries — leaving only keywords a blog post can rank for.

### 4. Sort by Volume (Descending)
Click the **Volume** column header to sort highest to lowest.

### 5. Select the Pillar Keyword
The pillar keyword should be:
- Highest-volume keyword a comprehensive guide (3,500–4,500 words) could realistically target
- Broad enough to encompass multiple subtopics (those become cluster posts)
- Clearly informational (what, how, why, guide, tips, or implying research/learning)
- Not branded, not location-specific

**Good pillar examples**: "land clearing methods" (1,600/mo), "how does excavation work" (880/mo), "stormwater management techniques" (260/mo)

**Avoid as pillar**: keywords below 100/mo, "near me" or city-based terms, transactional phrases ("hire", "cost of", "price")

### 6. Select 5 Cluster Keywords
Cluster keywords are the long-tail children of the pillar. Each one is a specific angle, sub-question, or use case:
- 3+ words (usually 4–7)
- Measurable volume (>50/mo; aim for >100)
- Could be fully answered in a focused 1,200–2,200 word post
- Links naturally back to the pillar post

Look through the next 10–20 results for patterns like "How to [do specific thing]", "[Service] for [specific situation]", "What is [specific component]", "Types of [service]". Also check the **Questions** tab in the left sidebar — these are almost always informational.

### 7. Handling Common SEMrush UI Issues

**Table is empty / shows a spinner**: SEMrush renders asynchronously. Scroll down, wait 3–5 seconds, then try reading again. If still empty, try a slightly broader or rephrased search term.

**Informational filter returns <5 keywords**: Remove the filter temporarily. Manually check the Intent column and pick rows labeled "Informational". Alternatively, switch to the **Questions** tab — all questions are inherently informational.

**Exact service name has very low volume** (e.g., "house pad construction" = 90/mo): Broaden to the parent category. "House pad construction" → try "building pad" or "site preparation for construction". The pillar blog can still directly support the service page even if the keyword is slightly broader.

**All top keywords are transactional**: Add qualifier words to the search: "[service] guide", "[service] methods", "[service] process", "how [service] works".

---

## Mangools KWFinder Workflow

### 1. Open KWFinder
Navigate to: `https://app.mangools.com/kwfinder`

The user should already be logged in. If the Chrome extension is connected, use it via the browser tools.

### 2. Set the Location
Click the location selector (the second dropdown next to the keyword input, defaults to "United States"). Type the city, DMA region, or country and click the matching result.

For local service businesses, the right setting is usually a **DMA region** (multi-county TV market) or city rather than the full country — this gives locally-relevant volume figures. Confirm the location with the user before searching.

### 3. Enable Trend and CPC Columns (once per session)
By default the table only shows Keyword, Search Volume, and KD. Enable additional columns:
1. Click the column-toggle icon to the right of the "Related keywords / Autocomplete / Questions" tabs
2. Check **Search Volume Trend (Trend)** and **Cost Per Click (CPC)**
3. Click outside the panel to close it

This setting persists across searches in the same session — you only need to do it once.

### 4. Search for Each Service
Type the core service term (same broad phrasing as SEMrush — "land clearing", not "land clearing services") and press Enter. Wait ~5 seconds for the page to populate.

For services with multiple sub-categories, run **separate searches** and merge results:
- Site prep: try "site preparation", "excavation", "land grading"
- Tree services: "tree removal" is usually broad enough to surface trimming, stump grinding, etc.
- Pond work: "pond restoration", "pond cleaning", "pond excavation"

If Mangools returns fewer than ~50 keywords for a seed, try a related broader term and merge.

### 5. Extract Keywords
Mangools virtualizes the keyword table — only ~15 rows are visible in the DOM at any time even when hundreds exist. **Do not scrape visible DOM rows**, as you'll get only a fraction of the data.

Instead, extract from React fiber state using `scripts/extract_keywords.js` from the Mangools keyword research skill (if available), executed via `javascript_tool`. This returns the full keyword list with: `keyword`, `sv` (search volume), `cpc`, `trend`, and `kd` (keyword difficulty).

If the extraction script isn't available, scroll through the table manually and record the top candidates, noting that you may not see the full result set.

### 6. Filter for Informational Intent
Mangools doesn't have a built-in intent filter like SEMrush, so you'll need to assess intent manually:

**Keep** (informational):
- "how to [service]", "what is [service]", "types of [service]", "guide to [service]", "[service] process", "[service] methods"
- Any keyword phrased as a question or implying research/learning

**Reject** (not informational):
- "[service] near me", "[service] cost", "hire [service]", "[service] company", "[service] contractor" — these are transactional or navigational and belong on service pages, not blog posts
- Brand names, equipment model numbers, DIY/retail terms

### 7. Select Pillar and Cluster Keywords
Apply the same criteria as SEMrush: one broad high-volume pillar, five specific long-tail clusters. Use the **Questions** tab in Mangools (the tab next to "Related keywords" and "Autocomplete") for additional informational ideas — question keywords are always informational.

### 8. Handling Common Mangools UI Issues

**Location dropdown won't respond to JS click**: Use computer-use mouse click on the dropdown coordinates instead of programmatic click — some Mangools UI elements need real mouse events.

**Extracted list is empty or tiny**: Make sure the page finished loading. Mangools sometimes briefly shows the previous query's data. Wait a few extra seconds and re-extract.

**React state structure has changed**: The extractor looks for a `memoizedProps.data` array whose first element has a `keyword` field. If Mangools has updated their app and the extractor returns "no data," the schema may have shifted — update the script to match the new shape.

---

## Using Both Tools Together

When both SEMrush and Mangools are available, use them together for the best results:

1. **Run SEMrush first** for each service — its national US volume figures and intent filter make it fast for identifying the pillar keyword and spotting cluster candidates.
2. **Run Mangools second** with the appropriate local location set — it surfaces locally-relevant volume and often surfaces different long-tail variants SEMrush misses, especially for niche services.
3. **Merge and de-duplicate** the results per service. If the same keyword appears in both tools with different volumes, note both figures and use the higher one.
4. **Select the best set**: pick the pillar from whichever tool showed higher volume for it, then fill the five cluster slots with the best long-tail keywords from either source.

This approach is especially valuable for local service businesses where national volume (SEMrush) and local volume (Mangools) can differ significantly.

---

## Recording Keyword Data

For each service, record in a structured format:

```
Service: [service name]
Pillar keyword: [keyword text] | [volume]/mo | Informational | [tool: SEMrush / Mangools / Both]
Cluster 1: [keyword text] | [volume]/mo | Informational | [tool]
Cluster 2: [keyword text] | [volume]/mo | Informational | [tool]
Cluster 3: [keyword text] | [volume]/mo | Informational | [tool]
Cluster 4: [keyword text] | [volume]/mo | Informational | [tool]
Cluster 5: [keyword text] | [volume]/mo | Informational | [tool]
```

---

## Volume Thresholds and Priority Mapping

| Pillar Keyword Volume | Priority | Notes |
|----------------------|----------|-------|
| >= 1,000/month | HIGH | Publish first; high competitive value |
| 300–999/month | MED | Mid-cycle publishing |
| < 300/month | LOW | Still worthwhile for topical authority, publish later |

Cluster keywords can have lower volume than the pillar — that's expected. Even 50–200/mo cluster keywords contribute to topical authority when the whole cluster is internally linked.

---

## What NOT to Include

Reject any keyword that:
- Has 0 or N/A volume (no data = no real searches)
- Is transactional: "hire [service]", "best [service] company", "[service] near me", "[service] cost"
- Is navigational: brand names, "[company name] reviews"
- Is so broad it can't be covered in a blog (e.g., "construction" alone)
- Duplicates a keyword already assigned to another service area
