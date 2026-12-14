# Readiness scoring and action priority

Use the matrix weights from [checklist.md](checklist.md). Default composite weights are SEO 50%, AEO 25%, GEO 25%. These are audit conventions. Platform rank and citation probability require separate evidence.

For each pillar:

1. Applicable weight = sum of weights for all rows except N/A.
2. Assessed weight = sum of Pass, Partial, and Fail row weights.
3. Coverage = 100 × assessed weight / applicable weight.
4. Score = 100 × (Pass weight + 0.5 × Partial weight) / assessed weight. Fail contributes zero points.
5. If applicable weight is zero, report N/A. If assessed weight is zero, show Unscored and 0% coverage. Below 60% coverage, report Unscored and show coverage. At 60% to below 80%, label a published score Provisional. At 80% or above, publish it with coverage and scope.

Example with no N/A rows. Pass weight 40, Partial weight 20, Fail weight 10, Unknown weight 30. Coverage is 70%. Score is 100 × (40 + 10) / 70 = 71.4, shown as 71/100 Provisional. If a 10-weight Unknown check is genuinely N/A instead, coverage becomes 70/90 = 77.8%. The readiness score stays the same.

Publish the composite only when all three pillars have publishable scores. Calculate it as 0.50 × SEO + 0.25 × AEO + 0.25 × GEO. If any pillar is provisional, label the composite Provisional. If useful, show the weighted average of pillar coverages under the same weights. Round once at display time and retain check-level statuses and weights for reproducibility. For explicitly single-pillar work, omit the composite. Keep AI visibility rates outside the readiness calculation.

## Prioritize actions

| Priority | Decision rule |
|---|---|
| P0 · Urgent | High-confidence, active, unintended blocker on a core objective with broad impact or impact on a business-critical landing page. Examples include accidental noindex across key templates or a priority URL returning 5xx. Confirm business intent and scope. |
| P1 · High | Verified high-impact issue affecting important pages, or prerequisite for several meaningful fixes. |
| P2 · Planned | Verified moderate or localized issue with a reasonable improvement path. |
| P3 · Optional | Verified low-impact polish or a supported experiment. |
| Verify | Unknown or weakly supported hypothesis. Specify the missing evidence, collection method, and likely owner. |

Judge impact using affected pages, demand, and business importance. Label exposure estimates and document the basis. Use High confidence for direct, reproducible evidence supporting the issue and scope, Medium for direct but limited evidence, and Low for an unverified hypothesis. Estimate effort as S (one owner, small change), M (template change or cross-team coordination), or L (migration or broader project). Within priority, order by dependencies, impact, confidence, then effort. Use acceptance tests and post-release measures. Avoid promising rankings, citations, or traffic gains.
