# Assessment matrix

Score each row once. For each row, define relevant subchecks and evaluate them across applicable sampled URLs, recording tested and affected counts. Mark Pass when all applicable subchecks are verified and satisfactory. Mark Fail for a verified material issue that defeats the row's objective on a priority URL or across a recurring template. Mark Partial for verified mixed results with a non-blocking deficiency. If a decisive defect already establishes Fail, retain it despite other gaps. Otherwise use Unknown when missing evidence could change the result. Record any missing portions even on a conclusive row.

| ID | Check and weight within pillar | Evidence and evaluation |
|---|---|---|
| S1 | Crawl and HTTP access · 15 | Compare requested and final URL, full redirect chain, status, robots rules for relevant agents, and edge responses. Look for loops, broken landing URLs, soft 404 symptoms, and unintended exclusions. |
| S2 | Index directives and canonicalization · 20 | Inspect HTML and headers, canonical target and its status, content similarity, internal links, and sitemap consistency. Check declared versus selected canonical and indexing state with available owner data. Keep observed index status separate from public directive checks. |
| S3 | Discovery and URL inventory · 15 | Review XML sitemap contents, indexable canonical URLs, crawl depth, HTML links, orphan candidates, pagination and facets. Evaluate hreflang reciprocity and locale/canonical alignment when relevant. Confirm orphans with a suitable inventory and crawl. |
| S4 | Mobile rendering and performance · 10 | Compare source with rendered mobile content, links and metadata. Check layout and important assets. Use field Core Web Vitals where available and identify URL or origin scope. Label Lighthouse or other lab diagnostics separately. Use current thresholds from the official documentation. |
| S5 | On-page relevance · 15 | Map target intent to page purpose. Inspect descriptive, differentiated titles and headings, helpful snippet copy, URL and internal anchor context, and meaningful alt text where applicable. Identify evidence of duplication or intent overlap. Avoid fixed title and copy length rules. |
| S6 | Content usefulness and reliability · 15 | Evaluate unique value, completeness, verifiable claims, accuracy, credible sourcing, author or business information where relevant, and evidence of substantive maintenance. Compare pages targeting the same intent and check material facts against original evidence. |
| S7 | Structured data · 10 | Inspect source/rendered JSON-LD, Microdata or RDFa. Check parse validity, appropriate type, properties, URLs, entity IDs, duplication and visible facts. Check engine feature policies separately using official docs and available validators. Missing optional markup is an opportunity only when a relevant use case exists. |
| A1 | Question and intent coverage · 30 | Sample real query data, customer questions, or documented public queries. Label hypothetical queries. Map each question to an appropriate page and identify missing, overlapping, or off-intent answers. |
| A2 | Direct answers and readable structure · 30 | Capture relevant passages. Check whether a concise, self-contained answer appears near its question and whether steps, tables, or lists clarify it. Include qualifications and use accessible text. |
| A3 | Evidence, context and currency · 25 | Verify answer claims, dates, units, geography, exceptions, and attribution. Prefer first-party data or original sources where available. |
| A4 | Entity clarity and answer discoverability · 15 | Check consistent naming, definitions, disambiguation, descriptive headings and navigable links to deeper answers. Compare source with rendered output for key answer passages. |
| G1 | Retrieval and policy alignment · 35 | Check relevant search/retrieval agents, robots rules and applicable snippet controls against intended policy. Inspect edge or access behavior from relevant evidence where available. Log training policy separately. If intent is unknown, record observed rules and mark alignment Unknown. |
| G2 | Citable content · 40 | Capture specific, supportable claims, first-hand evidence, methods, source links, date context, and usable canonical destinations. Check whether the evidence supports the claim when read independently. |
| G3 | Entity consistency and corroboration · 25 | Compare core identity, attributes, and facts across the site and relevant verified external sources or official profiles. Separate independent corroboration from first-party profiles and record contradictory evidence. |

## Apply by site type

- **Commerce.** Sample category, product, variant and out-of-stock pages. Compare visible price, availability and currency with markup and authorized feeds. Verify checkout-critical landing pages if within scope.
- **Local or service.** Sample service and location pages. Verify service areas, contact details, hours, and profiles against trusted evidence. Compare repeated location templates for distinct value.
- **Editorial or documentation.** Sample evergreen and time-sensitive articles. Check provenance, primary sources, versioning, author information where appropriate, and revision dates.
- **International or migrating.** Compare locale targeting and alternate URLs or old-to-new redirects. Check affected templates, old URL destinations, language/country codes, and retained discovery paths.

Cross-cutting defects may affect several checks when the impact on each objective is evidenced. Keep a single action for the root cause and disclose correlated scoring effects.
