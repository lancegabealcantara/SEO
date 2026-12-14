---
name: site-audit
description: |
  Produces a complete Blue Goat Marketing-style SEO site audit in Excel (.xlsx) format for any client website. Use this skill whenever a user asks to audit a website, run an SEO audit, check a site for issues, or fill out the site audit template. Trigger on: "audit this site", "do a site audit for [client]", "run the audit on [URL]", "fill out the site audit template", "check the site for SEO issues", or any request combining a website URL with audit/review/check/analysis. Also trigger when the user uploads Screaming Frog CSV exports and wants them processed into an audit report. Trigger even if the user just says "run the site audit" or drops a URL and says "audit it."
---

# Site Audit Skill

## What This Produces

A fully self-contained Excel workbook — no template files required. The skill has the full row structure, formatting rules, and styling logic embedded below. It produces:

- **Main "Website Audit" sheet** — every category filled with real findings, action plans, and notes
- **Supporting data sheets** — one tab per issue type containing the actual URL lists
- **Internal hyperlinks** — findings cells link to their supporting data tab
- **External hyperlinks** — any specific URL mentioned in findings is clickable
- **Green cells** — "no issues" findings highlighted with green fill + bold dark green text
- **Orange section headers** — matching the Blue Goat audit style

---

## Phase 1: Gather Context

Determine from the conversation:
1. **Target URL** — what site to audit
2. **Client name** — for the output filename
3. **Screaming Frog CSVs** — has the user uploaded SF exports? (check for `page_titles_all.csv`, `internal_html.csv`, etc.)
4. **Workspace folder** — where to save the final file

No template or reference files are needed. All structure and formatting is embedded in this skill.

---

## Phase 2: Data Collection

### Mode A — Screaming Frog CSVs Provided (Live Site)

Process these SF exports using pandas (low_memory=False):

| File | What to extract |
|------|----------------|
| `page_titles_all.csv` | Over 60 chars, under 30, missing, duplicates — exact counts + URL lists |
| `meta_description_all.csv` | Over 160, under 70, missing, duplicates |
| `h1_all.csv` | Missing H1, multiple H1 per page, duplicate H1 across pages |
| `images_all.csv` | File size (flag >200KB), extension breakdown, filename patterns (IMG_XXXX = unoptimized) |
| `internal_html.csv` | Word count per page, crawl depth, inlinks, indexability |
| `response_codes_redirection_(3xx).csv` | Redirects, trailing-space URLs (%20 in hrefs) |
| `response_codes_client_error_(4xx).csv` | Broken internal links — URL + inlink count |
| `canonicals_all.csv` | Mismatched canonicals (Address != Canonical Link Element 1) |
| `directives_all.csv` | Pages with noindex, pages that SHOULD be noindex (LP/thank-you pages) but aren't |
| `structured_data_all.csv` | Schema types per page — flag pages with 0 types |

Note: SF images export does NOT include alt text data. Always supplement with Mode B manual crawl.

### Mode B — Manual Web Crawl (Always Run)

Run regardless of SF availability. Use web fetch tools:

**Pages to fetch:** homepage, /about-us/, /services/ + all service sub-pages from sitemap, /gallery/, /faq/, /contact-us/

Per page, extract:
- Title tag + character count
- Meta description + character count
- H1 (flag missing, cross-page duplicates, non-keyword-targeted generic H1s)
- `<img>` alt attributes (flag missing/empty)
- Image filenames in `src` (IMG_XXXX = unoptimized)

**Technical fetches:**
- `/robots.txt` — disallow rules, crawl-delay, sitemap declaration
- `/sitemap.xml` or `/sitemap_index.xml` — structure, number of URLs
- `/llms.txt` — exists or missing
- `/privacy-policy/` — exists or 404
- `/sitemap/` (HTML sitemap) — exists or 404
- `/blog/` — real blog or 404
- HTTP→HTTPS redirect: check via curl or response headers
- Non-www→www redirect: check same way

**Other checks:**
- Custom favicon: `<link rel="icon">` in `<head>`
- Phone in header: visible tel: link in first 3000 chars of source
- Contact form: WPForms, Gravity Forms, or equivalent present
- Schema: extract `<script type="application/ld+json">` blocks — check for LocalBusiness, BreadcrumbList, Organization, FAQPage
- Social profiles: scan homepage source for Facebook, Instagram, X/Twitter, YouTube, LinkedIn URLs
- SSL: HTTPS in response headers
- Chat widget: scan for tawk, crisp, intercom, drift, tidio, freshchat, zendesk
- Google Analytics/Pixel: scan for GA4 tag, GTM, Facebook Pixel

**PageSpeed:** Do not block on obtaining the score. Link Desktop and Mobile cells to:
`https://pagespeed.web.dev/report?url=[SITE_URL]`
If score is obtained, write "XX/100" and link. Otherwise write "Run PSI manually — link to report."

### Mode C — Staging Site

If site is on a staging URL or SF exports aren't available:
- Use web fetch tools for all accessible pages
- Flag GSC, GA, and backlink rows as "N/A — staging environment"
- Use https://seoptimer.com or https://www.seobility.net via web fetch for supplemental checks
- Note in findings that data is from manual crawl

---

## Phase 3: Build the Excel File

Use **openpyxl**. Do not read any template file — use the exact row structure defined below.

### Column Widths
- A: 40, B: 55, C: 45, D: 25

### Row 1 — Header
- B1: "Findings", C1: "Action Plans", D1: "Notes"
- Font: Arial 11pt bold, centered

### Freeze Panes
`ws.freeze_panes = 'A2'`

### Styling Constants

```python
from openpyxl.styles import Font, PatternFill, Alignment

ORANGE     = "FF6D01"   # section header text color
GREEN_FILL = PatternFill(fill_type="solid", fgColor="C6EFCE")
GREEN_FONT = Font(name='Arial', bold=True, size=10, color="276221")
LINK_FONT  = Font(name='Arial', size=10, color="0563C1", underline="single")
SECTION    = Font(name='Arial', bold=True, size=11, color="FF6D01")
SUBCAT     = Font(name='Arial', bold=True, size=10)
NORMAL     = Font(name='Arial', size=10)
WRAP       = Alignment(wrap_text=True, vertical='top')
ORANGE_HDR = PatternFill(fill_type="solid", fgColor="FF6D01")  # for supporting sheet headers
```

---

## The Full Row Map

Build the "Website Audit" sheet using this exact structure. Column A = label, styled per the `type` column. Populate columns B/C/D with findings from your data collection.

| Row | Label | Type |
|-----|-------|------|
| 1 | (header row — Findings / Action Plans / Notes) | header |
| 2 | Website Control | section |
| 3 | Google Search Console | row |
| 4 | Target Country | row |
| 5 | Index Status | row |
| 6 | Crawl Errors | row |
| 7 | Submit XML Sitemap | row |
| 8 | Google Analytics | row |
| 9 | On-page Element Issues | section |
| 10 | Title Tags | subcat |
| 11 | Duplicates | row |
| 12 | Below 30 characters | row |
| 13 | Over 60 characters | row |
| 14 | Missing | row |
| 15 | Meta Descriptions | subcat |
| 16 | Over 160 characters | row |
| 17 | Below 70 characters | row |
| 18 | Duplicates | row |
| 19 | Missing | row |
| 20 | H1 Headings | subcat |
| 21 | Missing H1 / Multiple H1 Tags | row |
| 22 | Duplicates | row |
| 23 | On-page Copy | subcat |
| 24 | Number of Words | row |
| 25 | Blog | row |
| 26 | Custom Favicon | row |
| 27 | Images | subcat |
| 28 | Image File Names | row |
| 29 | Alt Tags | row |
| 30 | File Size | row |
| 31 | File Extension | row |
| 32 | Technical Issues | section |
| 33 | Canonical version | row |
| 34 | Redirect Chains | row |
| 35 | Pagination | row |
| 36 | 5xx Errors | row |
| 37 | Absolute URLs VS Relative URLs in internal links | row |
| 38 | Microformats / Schema / Data Structure | subcat |
| 39 | Breadcrumbs | row |
| 40 | Local Schema | row |
| 41 | Organization Schema | row |
| 42 | External Links Issues | section |
| 43 | Regain Link Value | row |
| 44 | Backlink Profile Analysis | row |
| 45 | Nofollow external links | row |
| 46 | Internal Links Issues | section |
| 47 | Broken Links to 404 Pages | row |
| 48 | Related Posts | row |
| 49 | Important pages not linked to from Home page | row |
| 50 | Footer links | row |
| 51 | Page Load Speed Issues | section |
| 52 | Desktop | row |
| 53 | Mobile | row |
| 54 | Website Usability | section |
| 55 | SILO | row |
| 56 | Main navigation menu | row |
| 57 | Improve Navigation Menu | row |
| 58 | Visible & Clickable Phone Number in the Header | row |
| 59 | Custom 404 page | row |
| 60 | HTML Sitemap | row |
| 61 | XML Sitemap | row |
| 62 | Robots.txt | row |
| 63 | llms.txt | row |
| 64 | URL Architecture | row |
| 65 | Mobile Usability | section |
| 66 | Mobile Version of Site | row |
| 67 | Text size (small) | row |
| 68 | Link Size (small / close in proximity) | row |
| 69 | Mobile-friendliness | row |
| 70 | Page Loading | row |
| 71 | Socials | section |
| 72 | Company Profile in All Major Social Media Platforms | subcat |
| 73 | Facebook | row |
| 74 | x.com | row |
| 75 | YouTube | row |
| 76 | Linkedin | row |
| 77 | Instagram | row |
| 78 | Local Business | section |
| 79 | Google Business Profile | row |
| 80 | Conversion Rate Optimization | section |
| 81 | Conversion Elements | subcat |
| 82 | Email Agent form | row |
| 83 | Contact Us Page Improvement | row |
| 84 | Landing Pages | row |
| 85 | Homepage Improvements | row |
| 86 | Navigation Menu Entries | row |
| 87 | NAP | row |
| 88 | Newsletter Subscription | row |
| 89 | SSL Certificate | row |
| 90 | Trust Rate | subcat |
| 91 | Testimonials | row |
| 92 | FAQs page | row |
| 93 | Improve About Us page | row |
| 94 | Privacy Policy | row |
| 95 | Website Security | section |
| 96 | Malware and Security Checks | row |

**Type → styling:**
- `section` → SECTION font (orange bold 11pt), no fill
- `subcat` → SUBCAT font (black bold 10pt), no fill
- `row` → NORMAL font (Arial 10pt), no fill (unless "no issues" → GREEN_FILL + GREEN_FONT)
- `header` → bold 11pt centered for B/C/D

---

## Hyperlink Rules

### External hyperlinks (`cell.hyperlink = url`)
- Any specific page URL mentioned in a finding → hyperlink that cell to the URL
- PageSpeed cells (rows 52, 53) → link to PSI report URL
- Social profile cells col B → link to the profile URL
- GBP cell (row 79) → link to Google Maps listing
- Sitemap, robots.txt cells → link to those file URLs

### Internal tab references — use plain text, NOT hyperlinks

Do NOT use openpyxl's `Hyperlink(location=)` for internal sheet references. When imported into Google Sheets, Excel internal sheet links get converted to GID format (`#gid=XXXXXXX`) which replaces the cell's display text with the raw GID string.

Instead, write the tab name as plain text at the end of the finding:

✅ Correct — plain text reference:
```
cell.value = "12 out of 15 pages have title tags over 60 characters
(data in 'over 60 char title tags' tab)"
cell.font = NORMAL  # no hyperlink set
```

❌ Wrong — internal hyperlink:
```python
cell.hyperlink = Hyperlink(ref=cell.coordinate, location="'over 60 char title tags'!A1")
# This breaks in Google Sheets — displays #gid=XXXXXXX instead of the finding text
```

Use **rich text** to make the tab reference bold and orange so it stands out from the finding text:

```python
from openpyxl.cell.rich_text import CellRichText, TextBlock
from openpyxl.cell.text import InlineFont

normal_font = InlineFont(rFont='Arial', sz=10)
tab_font    = InlineFont(rFont='Arial', sz=10, b=True, color='FF6D01')  # bold orange

cell.value = CellRichText(
    TextBlock(normal_font, "Finding text here\n"),
    TextBlock(tab_font,    "(data in 'tab name' tab)")
)
cell.hyperlink = None
```

Always load workbook with `rich_text=True` to preserve existing rich text. Works in both Excel and Google Sheets.

### Column A social labels (rows 73–77)
Hyperlink the label itself to the platform homepage:
- x.com → https://x.com
- YouTube → https://www.youtube.com
- Linkedin → https://www.linkedin.com/company/
- Instagram → https://www.instagram.com
- Facebook → https://www.facebook.com

---

## Green "No Issues" Styling

Apply `GREEN_FILL` + `GREEN_FONT` to column B cells where the finding is passing. Keep the text short. Examples:
- `"no issues"`
- `"no issues — all canonicals self-referencing, 0 mismatched"`
- `"no issues — SSL active, HTTPS enforced site-wide"`
- `"has favicon, no issues"`
- `"has profile — https://facebook.com/..."`
- `"no duplicate title tags"`
- `"no missing meta descriptions"`
- `"no issues — phone (XXX) XXX-XXXX visible and clickable in header"`

---

## Supporting Data Sheets

Create one sheet per issue type that has actual URL data. Only create sheets with real data — no empty sheets.

Each supporting sheet format:
- Row 1: orange header (`ORANGE_HDR` fill, white bold text, centered)
- `ws.freeze_panes = 'A2'`
- URL cells: `LINK_FONT` + `cell.hyperlink = url`

Standard sheets:

| Sheet Name | Columns |
|-----------|---------|
| `over 60 char title tags` | URL, Current Title Tag, Characters, Action |
| `under 30 char title tags` | URL, Current Title Tag, Characters, Action |
| `duplicate title tags` | URL, Title, Action |
| `missing title tags` | URL, Action |
| `over 160 char meta desc` | URL, Meta Description, Characters, Action |
| `missing meta descriptions` | URL, Page Title, Action |
| `duplicate H1` | URL, H1 Text, Action |
| `missing H1` | URL, Action |
| `oversized images` | Image URL, Size (KB), Size (MB), Action |
| `unoptimized images` | Image URL, Extension, Size (KB) |
| `images without alt text` | Image URL, Found On Page, Recommended Alt Text |
| `broken pages 404` | URL, Status, Inlinks, Action |
| `redirects 3xx` | URL, Status Code, Inlinks, Notes, Action |
| `noindex pages` | URL, Meta Robots, Action |
| `pages missing schema` | URL, Action |

---

## What to Write Per Category

### Website Control

| Row | Pass | Issue |
|-----|------|-------|
| Google Search Console | "has access" | "need to verify access" |
| Target Country | "US" (or relevant country) | — |
| Index Status | "X pages indexed" | "crawl errors — see issues" |
| Crawl Errors | "no crawl errors" | List LP pages without noindex, hello-world post, etc. |
| Submit XML Sitemap | "sitemap submitted at [URL]" (link it) | "no sitemap found" |
| Google Analytics | "has access" or "GA4 tag detected" | "need to verify — tag not detected in source" |

### On-Page: Titles, Meta, H1
Use exact counts from SF data. "12 out of 15 pages" not "most pages." Create supporting sheets for each issue. Link findings cells to their sheet with an internal hyperlink.

### Word Count
Pull from `internal_html.csv` Word Count column. Flag pages under 300 words as thin. Always specifically note the Gallery page word count (usually critically low) and Contact page.

### Images
- Filenames: Count generic IMG_XXXX names → create "unoptimized images" sheet
- Alt tags: Count missing `alt=""` from manual crawl → create "images without alt text" sheet with recommended alt text
- File size: From SF — "X out of Y images over 200KB; Z over 1MB" → create "oversized images" sheet sorted largest first
- Extension: Count JPG/PNG vs WebP from SF

### Schema
If SF structured data shows 0 types on all pages, flag all three schema rows (Breadcrumbs, Local Schema, Organization Schema) as issues. Note: Rank Math/Yoast output inline JSON-LD that SF sometimes misses — recommend verifying via Google Rich Results Test.

### Socials
- Found: Green cell "has profile — [URL]", link cell to profile, hyperlink col A label to platform
- Not found: Normal cell "no profile found", action = "create [platform] profile", hyperlink col A label to platform homepage

### Landing Pages (row 84)
Check SF directives export — are LP/thank-you pages set to noindex? If not, flag as critical issue.

### NAP (row 87)
Check: Is full Name + Address + Phone consistent in the footer on ALL pages? Is address on the contact page? Is the footer only showing phone/email but missing the street address?

### Privacy Policy (row 94)
Is the page present? Is it linked in the footer? This is a legal requirement for any site using GA, contact forms, or ad pixels.

---


## Phase 6: Pre-Delivery Verification

Before presenting the file, run this verification script to confirm all internal hyperlinks resolve correctly:

```python
import openpyxl
from openpyxl.worksheet.hyperlink import Hyperlink

wb = openpyxl.load_workbook('your_audit_file.xlsx')
ws = wb['Website Audit']
sheet_names = wb.sheetnames

print("=== INTERNAL HYPERLINK CHECK ===")
broken = []
ok = []

for row in ws.iter_rows():
    for cell in row:
        if cell.hyperlink:
            hl = cell.hyperlink
            location = hl.location if hasattr(hl, 'location') else None
            target = hl.target if hasattr(hl, 'target') else None

            # Check internal links (location property, no # prefix)
            if location:
                # Extract sheet name from "'Sheet Name'!A1"
                sheet_ref = location.split('!')[0].strip("'")
                if sheet_ref in sheet_names:
                    ok.append(f"Row {cell.row}: ✓ '{sheet_ref}'")
                else:
                    broken.append(f"Row {cell.row}: ✗ '{sheet_ref}' NOT FOUND in workbook")

            # Flag any internal links accidentally stored as target (wrong method)
            elif target and target.startswith("#'"):
                broken.append(f"Row {cell.row}: ✗ Stored as target (wrong format): {target}")

for msg in ok:
    print(msg)
if broken:
    print("\n--- BROKEN LINKS ---")
    for msg in broken:
        print(msg)
else:
    print("\n✓ All internal hyperlinks verified — no broken links found.")
```

**Fix any broken links before saving:**
- If a link shows `location=None` and `target="#'Sheet Name'!A1"` → rebuild using `Hyperlink(ref=cell.coordinate, location="'Sheet Name'!A1")`
- If a sheet name in the link doesn't match an actual tab → either rename the sheet or update the link

Only present the file to the user once all internal links pass this check.

## Output File

**Name:** `[Client Name] Site Audit.xlsx`
**Save to:** The connected workspace folder (wherever the user is working from)
**Present** the file to the user using the present_files tool

---

## Quality Checklist

Before saving:
- [ ] All 96 rows populated — no blank B cells
- [ ] Section rows styled orange bold (SECTION font)
- [ ] Subcategory rows styled black bold (SUBCAT font)
- [ ] All "no issues" cells have GREEN_FILL + GREEN_FONT applied
- [ ] All internal hyperlinks reference sheets that exist in the workbook
- [ ] All supporting sheets have orange header row and freeze panes at A2
- [ ] Column widths: A=40, B=55, C=45, D=25
- [ ] Run Phase 6 verification script — all internal links return ✓ before presenting
- [ ] File saved and presented to user

---

## Core Principles

- **Fully self-contained.** No template or reference files needed — everything is embedded here.
- **Never leave blank findings.** If data isn't available, write "need to verify" + action plan.
- **Exact numbers beat vague language.** Use SF data for precise counts whenever available.
- **Short green cells, detailed issue cells.** "no issues" = one clean line. Issues = specific numbers, URLs, and clear action steps.
- **Always create supporting sheets** for any finding that has a list of affected URLs — this is what makes the audit actionable.
