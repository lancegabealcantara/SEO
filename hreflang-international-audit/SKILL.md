---
name: "hreflang-international-audit"
description: "Audit and generate hreflang for multi-country or multi-language sites (e.g. US, AU, UK, CA, PH, fr-CA): tag validity, return links, canonicals, x-default, sitemaps, redirects and real localisation."
---

# Hreflang & International SEO Audit

For sites serving more than one country or language, such as English variants for the US, AU, UK, CA, NZ and PH, or French for Canada. Checks that each market gets its own version in search, and that variants don't compete or get folded together as duplicates.

## Inputs
1. Domain(s) and structure: ccTLDs (.com.au, .co.uk, .ca), subfolders (/au/, /uk/), or subdomains
2. Target markets and languages, and which version is the global fallback
3. Crawl access: Screaming Frog (hreflang tab and reports) preferred, or a crawl export; plus the XML sitemaps

If a client file exists in memory, read it first.

## Step 1 — Inventory
- List every locale version and its URL pattern. Note the implementation method: HTML `<link>` tags, HTTP headers (for PDFs) or XML sitemap. Use one method consistently.
- Build a URL-equivalence matrix: page → its equivalents in each locale.

## Step 2 — Tag validation
- **Codes**: language is ISO 639-1, region is ISO 3166-1 alpha-2. Common errors are en-UK (should be en-GB), en-EU and fr-QC (not valid). Valid examples: en-US, en-AU, en-GB, en-CA, fr-CA, en-PH, en-NZ.
- **Self-reference**: each page lists itself.
- **Return links**: if A points to B, B must point back to A. Missing return links are the most common failure.
- **Targets**: every hreflang URL returns 200, is indexable, isn't redirected, and is the canonical. Flag any pointing to 3xx, 4xx, noindex or non-canonical URLs.
- **Canonicals**: each locale page canonicalises to itself, never to another country's version.
- **x-default**: present for the global or selector page if one exists.
- **One URL per code**: no duplicate language-region assignments.
- **Absolute URLs** with the correct protocol and host.

## Step 3 — Localisation quality
Hreflang only works if the versions are genuinely different. Check each variant:
- Spelling and terminology (US vs AU, UK and CA English; fr-CA rather than European French for Quebec)
- Currency, pricing, units, phone numbers, addresses, office locations
- Legal and compliance text, shipping and returns, and country-specific proof (clients, reviews, case studies)
- Title and meta localised, not copied
Near-identical English variants risk Google choosing one canonical for all of them. Recommend the minimum localisation needed.

## Step 4 — Redirects and geo signals
- No forced IP- or language-based redirects that stop Googlebot (mostly US-based) or users reaching other versions. Use a dismissible banner or selector instead.
- Internal links between locale versions (a country/language switcher)
- Search Console property per locale where possible
- Sitemaps: per-locale sitemaps listed in robots.txt; xhtml:link alternates are correct if hreflang is done in the sitemap

## Step 5 — Performance check (if data available)
Use GSC by country, or Semrush databases per market, to find the wrong locale ranking in a market (e.g. the US page ranking in Australia). These are the priority fixes.

## Generate mode
Produce the tag set or sitemap XML for each page template, and list placeholders for any missing equivalents. Example pattern:
```html
<link rel="alternate" hreflang="en-US" href="https://example.com/page/" />
<link rel="alternate" hreflang="en-AU" href="https://example.com/au/page/" />
<link rel="alternate" hreflang="en-GB" href="https://example.com/uk/page/" />
<link rel="alternate" hreflang="en-CA" href="https://example.com/ca/page/" />
<link rel="alternate" hreflang="en-PH" href="https://example.com/ph/page/" />
<link rel="alternate" hreflang="x-default" href="https://example.com/page/" />
```

## Output
- Sheets artifact (or .xlsx): URL matrix and issue list (URL, locale, issue type, severity, fix)
- Docs summary: health score (share of URLs with valid, reciprocal hreflang, computed in code), top issues, localisation gaps, wrong-locale ranking cases, implementation plan for developers

## Rules
- Hreflang is a hint, not a directive. Don't promise it forces rankings.
- Only pair pages that are true equivalents.