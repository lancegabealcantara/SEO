---
name: "schema-markup-generator"
description: "Detect, validate and generate Schema.org JSON-LD for a page or site in any market (US, AU, UK, CA) or industry: audit existing markup, flag errors and mismatches, write paste-ready code, and scope schema work for a quote."
---

# Schema Markup Generator

Three modes. Pick from the request; ask if unclear.
- **Audit**: find and validate existing structured data on URLs
- **Generate**: write new JSON-LD for given pages
- **Scope**: plan schema across a site and estimate effort for a quote

## Market and industry setup
Confirm the market and industry first. Write explanations in the client market's English (US, Australian, British or Canadian; fr-CA content for Quebec). Code stays in standard Schema.org vocabulary, localised as below.

| | US | AU | UK | CA |
|---|---|---|---|---|
| addressCountry | US | AU | GB (not UK) | CA |
| addressRegion | state code (CA, NY) | state (NSW, VIC, QLD) | county or omit | province code (ON, BC, QC) |
| postalCode | ZIP (5 or ZIP+4) | 4-digit postcode | postcode (SW1A 1AA) | postal code (K1A 0B1) |
| telephone | +1 ... | +61 ... | +44 ... | +1 ... |
| priceCurrency | USD | AUD | GBP | CAD |

Use inLanguage (en-US, en-AU, en-GB, en-CA, fr-CA). On multi-country sites, give each locale its own WebPage and LocalBusiness data, and keep it consistent with hreflang (see hreflang-international-audit). If a client file exists in memory, read it first.

## Getting the markup
- Preferred: Screaming Frog (structured data extraction / sf_url_info) or a crawl export the user supplies.
- Otherwise fetch the page HTML and extract every `<script type="application/ld+json">`, plus microdata/RDFa if present. Note that some fetch tools strip JSON-LD; if nothing comes back, say so rather than reporting "no schema".
- Check whether markup is injected by JavaScript (e.g. via a plugin or GTM) — Google can read it, but other crawlers and AI engines may not.

## Audit checks
For each block:
1. **Syntax** — valid JSON, correct @context, @type spelled correctly
2. **Required and recommended properties** for the rich result Google supports for that type
3. **Content match** — every value must be visible on the page and agree with it (name, address, phone, prices, ratings, author, dates). Mismatches are high severity.
4. **Entity graph** — Organization/LocalBusiness defined once with a stable @id (e.g. https://domain/#organization) and referenced elsewhere; WebSite, WebPage, BreadcrumbList linked; Person for authors with sameAs to real profiles
5. **Duplication/conflict** — multiple plugins outputting competing Organization or Product blocks
6. **Eligibility realities** — FAQ rich results are limited to authoritative government/health sites; HowTo rich results are deprecated; self-serving review stars on LocalBusiness/Organization are not shown. The markup can still help understanding, but don't promise rich results. Check Google's current Search Gallery for recent removals before advising.
7. **Policy** — no markup for hidden content, fake reviews or misleading info

Severity: Critical (invalid/blocking or misleading) · Warning (missing recommended / mismatch-prone) · Pass.

## Type selection guide
- Every site: Organization (or the most specific LocalBusiness subtype), WebSite, WebPage, BreadcrumbList
- Service businesses: LocalBusiness subtype, Service with areaServed (City, State or AdministrativeArea, Country), openingHoursSpecification, geo
- Industry subtype cheat-sheet:
  - Legal: LegalService, Attorney (US use; for AU, UK and CA use LegalService and describe lawyers or solicitors in text)
  - Health: Dentist, MedicalClinic, Physician, Optician, Pharmacy
  - Trades and home: HomeAndConstructionBusiness (Plumber, Electrician, RoofingContractor, HVACBusiness, Locksmith, MovingCompany, PestControl? use HomeAndConstructionBusiness or LocalBusiness with a description)
  - Hospitality: Restaurant, Hotel, LodgingBusiness
  - Automotive: AutoDealer, AutoRepair
  - Real estate: RealEstateAgent
  - Finance: FinancialService, AccountingService, InsuranceAgency
  - Education: EducationalOrganization, Course
  - Employment and staffing: EmploymentAgency, JobPosting
  - SaaS and software: SoftwareApplication or WebApplication with offers
  - Industrial and B2B manufacturing: Organization or LocalBusiness plus Product and Service
  - Nonprofit: NGO, with nonprofitStatus
- Multi-location: one LocalBusiness per location page, each with its own @id, linked to parent Organization via parentOrganization/department
- Content: Article/BlogPosting with author Person, publisher, datePublished, dateModified, image
- Products: Product + Offer (+ AggregateRating only from genuine on-site reviews); MerchantReturnPolicy and shippingDetails for ecommerce
- Medical/health: MedicalClinic, Physician, MedicalProcedure. Be conservative: no claims beyond what the page states, and follow the market's health advertising rules (e.g. AU AHPRA/TGA, US FTC/FDA, UK ASA/GMC, CA provincial colleges). Don't mark up testimonials where the market bans them.
- People/E-E-A-T: Person with jobTitle, worksFor, alumniOf, knowsAbout, sameAs
- Events, Course, JobPosting, VideoObject, Recipe as relevant

## Generate mode
- Output one consolidated `@graph` per page template where possible.
- Use real values from the page; use `{{PLACEHOLDER}}` only where data is missing and list those for the client.
- Provide: the code block, where to install it (theme, plugin, GTM, CMS field), and a test step (Rich Results Test + Schema Markup Validator).
- For CMS sites (WordPress etc.), say whether an existing plugin (Yoast/Rank Math) should be configured instead of hand-coded, to avoid duplicates.

## Scope mode (for quotes)
Produce a table: page template · count of pages · schema types · data source (manual vs dynamic) · complexity (Low/Med/High) · estimated hours. Note dependencies (developer access, plugin licence, review data, location data) and a maintenance recommendation.

## Output
- Audit: summary grade, issue table (URL, type, issue, severity, fix), then corrected code
- Generate: code blocks per template + install notes + placeholder list
- Scope: effort table + assumptions
Use an xlsx/Sheets artifact for multi-URL audits; a Docs artifact for client-facing write-ups.