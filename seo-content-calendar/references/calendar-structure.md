# Content Calendar — Excel Structure Reference

## Overview

The Excel file has three sheets:
1. **Content Calendar** — the full publishing schedule (one row per blog post)
2. **Keyword Summary by Service** — condensed view of pillar keyword + cluster keywords per service
3. **How to Use This Calendar** — strategy guide and instructions for the client

---

## Sheet 1: Content Calendar

### Column Definitions

| Col | Header | Description | Example |
|-----|--------|-------------|---------|
| A | # | Sequential blog number (1, 2, 3…) | 1 |
| B | Service Area | The service category this blog supports | Land Clearing Services |
| C | Blog Type | PILLAR, CLUSTER, or QUESTION | PILLAR |
| D | Blog Title | Full, human-readable blog title | The Complete Guide to Land Clearing: Methods, Costs & What to Expect |
| E | Target Keyword | Exact keyword phrase from SEMrush | land clearing methods |
| F | Monthly Search Volume | Integer from SEMrush | 1,600 |
| G | Search Intent | Always "Informational" for all entries | Informational |
| H | Service Page URL | Relative URL slug of the service page this blog supports | /land-clearing-services/ |
| I | Publish Month | Month YYYY format | May 2026 |
| J | Priority | HIGH / MED / LOW based on volume thresholds | HIGH |
| K | Word Count Target | Target word count range as text | 3,500–4,500 |
| L | Status | Starting value: "To Do" | To Do |
| M | Notes / CTA | Internal linking instructions + call to action guidance | Cluster blogs should link to this pillar. CTA: Free site assessment. |

### Row Structure
- **Row 1**: Title banner (merged A1:M1) — e.g., "[Client Name] — SEO Content Calendar"
- **Row 2**: Sub-header info (merged A2:M2) — e.g., "May 2026 – Feb 2028 | 66 Blogs | 11 Service Areas | Pillar + Cluster Strategy"
- **Row 3**: Column headers (bold, colored background)
- **Rows 4+**: Data rows (one per blog post)

### Frozen Pane
Freeze at `A4` so the title banner and column headers stay visible while scrolling.

---

## Color Coding

### Row Colors (Fill)

**Pillar Blog rows**: Light green
- RGB: (198, 239, 206) — Excel hex: `C6EFCE`

**Question Blog rows** (`QUESTION`): One blog per individual People-Also-Ask question (never a bundled FAQ). One consistent color across ALL services so the Questions category reads as distinct from pillars and clusters. Suggested: light gold — RGB (255, 230, 153) — Excel hex `FFE699`. Every `QUESTION` row uses this same fill.

**Cluster Blog rows**: Service-specific pastel. Assign one unique pastel per service area and keep it consistent across all 5 cluster rows for that service. Suggested palette (adjust as needed for number of services):

| Service # | Color Name | RGB |
|-----------|------------|-----|
| 1 | Light blue | (189, 215, 238) |
| 2 | Light lavender | (220, 198, 224) |
| 3 | Light peach | (252, 228, 214) |
| 4 | Light yellow | (255, 242, 204) |
| 5 | Light teal | (201, 240, 240) |
| 6 | Light rose | (255, 199, 206) |
| 7 | Light sage | (198, 224, 180) |
| 8 | Light lilac | (230, 220, 255) |
| 9 | Light amber | (255, 235, 156) |
| 10 | Light sky | (189, 228, 255) |
| 11 | Light mint | (196, 255, 222) |

### Priority Cell Colors (Column J only)
- **HIGH**: Red fill, white bold text — RGB fill: (255, 0, 0)
- **MED**: Orange fill, white bold text — RGB fill: (255, 165, 0)
- **LOW**: Green fill, white bold text — RGB fill: (0, 128, 0)

### Header Row (Row 3)
- Dark teal fill — RGB: (0, 112, 192)
- White bold text

### Title Banner (Row 1)
- Dark navy fill — RGB: (31, 73, 125)
- White bold text, 14pt

---

## Blog Title Conventions

### Pillar Blog Titles
Format: "The Complete Guide to [Service]: [Key Benefit or Central Question]"

Examples:
- "The Complete Guide to Land Clearing: Methods, Costs & What to Expect"
- "Stormwater Management: A Complete Guide for Property Owners"
- "Everything You Need to Know About Excavation: Process, Equipment & Costs"

Alternative pillar formats:
- "What Is [Service]? How It Works, When You Need It & What to Expect"
- "[Service]: The Ultimate Guide for [Audience]"

### Cluster Blog Titles
Use a specific angle per cluster. Good angles:

| Angle | Title Format | Example |
|-------|-------------|---------|
| How-to process | "How to [Do Specific Thing]" | "How to Prepare Your Land for a New Home Build" |
| Problem/need | "X Signs You Need [Service]" | "5 Signs You Need Professional Land Clearing Before Building" |
| Types/options | "Types of [Service Method]: Which One Is Right for You?" | "Types of Land Clearing Methods: Which One Is Right for Your Property?" |
| Local context | "Land Clearing in [Region]: What Homeowners Should Know" | "Land Clearing in Texas: Regulations, Costs & What to Expect" |
| Cost/expectations | "How Much Does [Service] Cost? A Complete Breakdown" | "How Much Does Land Clearing Cost? A Complete Breakdown" |
| Benefits/reasons | "X Benefits of [Service] Before Starting Construction" | "7 Benefits of Professional Forestry Mulching" |
| What to expect | "What to Expect During [Service]" | "What to Expect During a Site Grading Project" |
| Equipment | "What Equipment Is Used for [Service]?" | "What Equipment Is Used for Demolition?" |
| DIY vs. Pro | "DIY vs. Professional [Service]: What You Need to Know" | "DIY vs. Professional Land Clearing: What You Need to Know" |

---

## Scheduling Logic

The publish schedule should:
1. Start from the current month + 1 (or a date the client specifies)
2. Publish approximately **4 blogs per month**
3. Order within each month: prioritize HIGH priority blogs first, then MED, then LOW
4. Keep each service together — after the pillar, publish its 5 cluster posts and then all of its QUESTION posts before moving to the next service's pillar
5. Label each cell in the format: **Month YYYY** (e.g., "May 2026", "June 2026")

### Example schedule for 66 blogs at 4/month:
- Month 1–2: Service 1 (pillar + 5 clusters + service 2 pillar = 7 posts across 2 months)
- Continue grouping service pillars with their clusters
- Total duration: ~17 months for 66 posts at 4/month

---

## Sheet 2: Keyword Summary by Service

One row per service area. Columns:

| Col | Header | Example |
|-----|--------|---------|
| A | Service Area | Land Clearing Services |
| B | Pillar Keyword | land clearing methods |
| C | Pillar Volume (mo) | 1,600 |
| D | Priority | HIGH |
| E | Cluster Keywords | land clearing for residential property; types of land clearing methods; how to clear land for building; what is forestry mulching; land clearing permit requirements |
| F | Total Est. Volume | 2,890 |
| G | Service Page URL | /land-clearing-services/ |

---

## Sheet 3: How to Use This Calendar

Include these 8–10 instructional rows (label each as a numbered tip or section):

1. **Pillar vs. Cluster**: Pillar blogs are broad, comprehensive guides targeting your highest-volume informational keyword. Cluster posts are focused articles targeting long-tail variations. Both types support your service pages.

2. **Internal Linking Rule**: Every cluster post MUST include a contextual link to its pillar blog. The pillar should also link to its clusters. This link structure is how Google understands your topical authority.

3. **Word Count Targets**: Pillar posts = 3,500–4,500 words. Cluster posts = 1,200–2,200 words. Question posts = 1,200–1,800 words (one focused question each). Do not pad with filler — length should match the depth of the topic.

4. **Publishing Cadence**: Aim for 4 posts/month. Consistency matters more than speed. Set a realistic schedule and stick to it.

5. **Priority Order**: Publish HIGH priority blogs first — they have the most search volume and will generate the fastest ROI. MED and LOW priority blogs build out your topical coverage over time.

6. **Status Tracking**: Update the Status column as you go: To Do → In Progress → In Review → Published → Promoted. Add the actual publish date in the Notes column once live.

7. **AI Search Optimization**: Structure each blog with a direct answer in the first 2–3 sentences of each section (inverted pyramid). Add an FAQ section at the end targeting "People Also Ask" questions. This helps your content appear in Google AI Overviews and ChatGPT results.

8. **Schema Markup**: Add FAQPage schema to every blog post. Add HowTo schema to step-by-step posts. Add Article schema with datePublished and dateModified to all posts.

9. **Updating Old Posts**: After 6 months, revisit published posts. Update statistics, add new FAQs, expand thin sections. Freshness is a ranking signal.

10. **CTA on Every Post**: Each blog must end with a call to action tied to the service it supports. Example: "Ready to start your land clearing project? Contact us for a free site assessment."

---

## openpyxl Implementation Notes

```python
from openpyxl import Workbook
from openpyxl.styles import Font, PatternFill, Alignment, Border, Side
from openpyxl.utils import get_column_letter

# Font: Arial throughout
# Header fill: PatternFill('solid', start_color='006FC0')  # Dark teal
# Title fill: PatternFill('solid', start_color='1F497D')   # Dark navy
# Pillar row fill: PatternFill('solid', start_color='C6EFCE')  # Light green
# HIGH priority: PatternFill('solid', start_color='FF0000')
# MED priority: PatternFill('solid', start_color='FFA500')
# LOW priority: PatternFill('solid', start_color='008000')

# Freeze pane
ws.freeze_panes = 'A4'

# Wrap text on all data cells
for row in ws.iter_rows():
    for cell in row:
        cell.alignment = Alignment(wrap_text=True, vertical='top')

# Column widths (approximate)
col_widths = {
    'A': 5,   # #
    'B': 22,  # Service Area
    'C': 10,  # Blog Type
    'D': 45,  # Blog Title
    'E': 30,  # Target Keyword
    'F': 12,  # Volume
    'G': 14,  # Intent
    'H': 22,  # Service Page URL
    'I': 12,  # Publish Month
    'J': 10,  # Priority
    'K': 16,  # Word Count
    'L': 10,  # Status
    'M': 40,  # Notes
}

# Row heights
# Header rows (1–3): 25–30pt
# Pillar rows: 45pt
# Cluster rows: 35pt
```

After saving with openpyxl, run the recalc script if formulas are present:
```bash
python scripts/recalc.py output.xlsx
```
