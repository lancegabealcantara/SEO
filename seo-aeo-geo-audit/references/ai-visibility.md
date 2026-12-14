# AI visibility and answer-feature testing

## Review controls

Build a per-host matrix with platform, agent or control, documented purpose, applicable rule for the tested path, intended policy, observed access evidence, and action. Verify current names and behavior in [sources.md](sources.md).

- For Google Search AI features, verify ordinary Search eligibility and applicable snippet and generative AI controls. Review Google-Extended separately using its current documented scope. Check Search Console controls only with authorized evidence.
- For OpenAI, distinguish OAI-SearchBot for search, GPTBot for potential training use, and ChatGPT-User for user-triggered access. For Anthropic, distinguish Claude-SearchBot, ClaudeBot, and Claude-User using the published definitions.
- For Bing and other platforms, consult current platform documentation. Review CDN or firewall restrictions with authorized evidence, such as verified bot logs. A synthetic user agent indicates how the test request was handled.
- Record intentional exclusions as policy choices. Where policy is unknown, ask the owner to verify it before changing any controls. Treat experimental files or markup as optional experiments only if the user requests them and they have a testable hypothesis.

## Build a reproducible prompt panel

1. Default to 8–12 representative prompts across informational questions, comparisons, commercial recommendations and branded fact checks, plus local queries where applicable. Use user or query data when available. Record source, market, language, target domain, relevant competitors, and expected facts before running. Keep branded and unbranded results separate.
2. Choose available surfaces such as Google AI Overviews or AI Mode, ChatGPT Search, Microsoft Copilot or Bing, Claude web search, and Perplexity according to the user's market. For AEO, optionally observe featured snippets or related-question answers using the corresponding search surface. Use actual interfaces, supported tools, or supplied captures. A general web search or a simulated model answer cannot substitute for a run on the named surface.
3. Capture exact prompt, surface and search mode, model if displayed, timestamp and time zone, locale, device or session context if relevant, response excerpt or capture, cited URLs, and competitor names. For repeat runs use fresh sessions where possible. Track run number, keep the panel fixed for comparisons, and repeat important prompts at least twice where feasible. Mark missing repeat tests as a limitation.
4. Code each attempt as Answer shown, Feature absent, or Unavailable. Feature absent means the requested feature was observable but did not appear for that prompt. Unavailable covers access, tool, or capture failure. For answers shown, separately record target citation with destination URL, target mention, competitor citations, and whether each scorable target claim was supported, contradicted, or unverifiable. Resolve link destinations when possible and keep raw and normalized URLs. A brand string with an ambiguous identity requires manual review.

## Report metrics by surface and prompt segment

- **Run coverage** = observable attempts / planned attempts. Observable attempts include answers shown and confirmed feature absences.
- **Feature appearance** = answers shown / observable attempts.
- **Target citation rate** = answers with at least one verified target-domain citation / answers shown. Count each run once. A mention without a source link contributes to mention rate only.
- **Target mention rate** = answers that explicitly name the target entity / answers shown. A cited URL can appear without an explicit mention.
- **Factual accuracy** = supported target claims / verifiable target claims. Show counts for contradicted and unverifiable claims separately.
- **Competitor comparison** uses the same panel, denominator, and citation rules for each competitor. Show per-domain rates and top cited URLs as appropriate. Each answer can cite multiple domains.

Show numerator and denominator for every metric. Use unavailable or undefined for a zero denominator. Example with 10 planned attempts, 2 unavailable, 3 confirmed feature absences, 5 answers, and 2 cited answers. Coverage is 8/10, feature appearance is 5/8, and citation rate is 2/5. Interpret results as snapshots of the tested panel and settings. Keep platform owner data, manual tests, and referral analytics separate, with their dates and attribution limits.
