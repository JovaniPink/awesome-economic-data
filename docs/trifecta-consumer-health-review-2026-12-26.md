# Source review: Trifecta Consumer Health

Completed from the template in `docs/source-review-template.md`. One record for the
canonical URL below.

## Trifecta Consumer Health

### Review scope and identity

| Field | Record |
| --- | --- |
| Review date and method | 2026-12-26; publisher self-review by Trifecta Signals (Sappen LLC) prepared with material AI assistance. Every figure below was read from the live endpoint on the review date. |
| Publisher and canonical URL | Trifecta Signals; https://trifectasignals.com/consumer-health (data endpoint: https://trifectasignals.com/consumer-health-data.json) |
| Existing catalog identity | Proposed new URL; this contribution adds an explicit creation date of 2026-12-26 on admission. |
| Scope and evidence | All 44 statistics in the JSON feed, across six sections (The Debt Levels; Delinquency & Stress; Debt vs Income & Savings; Employment; Spending & Discretionary; Credit Conditions), inspected at the endpoint on 2026-12-26; the feed's generatedAt stamp was 2026-12-25T17:05:39Z. Publisher documentation: https://trifectasignals.com/api and the Basic Terms in the publisher's public-api README, both checked 2026-12-26. |

### Measurement contract

| Field | Record |
| --- | --- |
| Measure and evidence type | Observed statistics published by U.S. source agencies (including the New York Fed Household Debt and Credit report and BLS series), republished by Trifecta Signals. Not a survey, model, or estimate produced by the publisher. |
| Population and selection | U.S. households as covered by each underlying agency series. The 44 series are the publisher's selection; coverage follows the source agencies. |
| Units and transformations | Each statistic carries its own unit, value, formatted value, and as-of label in the feed (for example, Total Household Debt $19.11T as of Q3 2026, source NY Fed). No adjustment or smoothing is applied by the publisher beyond what the source published. |
| Comparability and changes | Reference periods and frequencies differ across series (monthly, quarterly, annual). Agencies revise their figures on their own schedules, so feed values are current-vintage, not as-first-published. |

### Timing and vintage

| Field | Record |
| --- | --- |
| Reference period | Per statistic; the latest quarterly credit aggregates are Q3 2026. |
| Collection period | By the source agencies; not applicable to the publisher beyond retrieval. |
| Publication and vintage | The feed is regenerated as agencies publish. No vintage archive is offered. |
| Retrieval date and observed coverage | Retrieved 2026-12-26; 44 statistics returned. |
| Cadence and freshness limits | The feed states values are the latest published observations; update timing follows agency release schedules, not a fixed publisher cadence. |

### Access and artifact receipt

| Field | Record |
| --- | --- |
| Tested route and conditions | Public HTTPS GET of the JSON endpoint; no authentication, account, or payment. The landing page https://trifectasignals.com/consumer-health returned HTTP 200 on 2026-12-26. |
| Retrieved artifact | consumer-health-data.json: a JSON object whose statistics array holds 44 records, each with key, name, section, value, formatted value, unit, as-of date and label, frequency, source name, and source URL. |
| Snapshot identity | Mutable URL only; no immutable revision link or file hash was captured. |
| Untested access | The publisher's MCP tool for the same dataset was not separately tested for this review. |

### Terms and interpretation limits

| Field | Record |
| --- | --- |
| License and terms evidence | Publisher's Basic Terms in the public-api README (https://github.com/trifectasignals/public-api), checked 2026-12-26: the data is free for any use, personal or commercial, provided as-is without warranty. Underlying agency statistics remain subject to their own publishers' terms. |
| Reuse and attribution | The documented condition is a credit link ("Data: Trifecta Signals") to the feed's page. The documentation repository itself is all rights reserved; no open license is granted over the compilation. |
| Interpretation limits | A compilation, not an independent measurement. Mixed frequencies and current-vintage values limit point-in-time research; use agency vintages for that. |

### Catalog decision and follow-up

| Field | Record |
| --- | --- |
| Catalog action | Add, proposed in the accompanying pull request. |
| Unresolved checks | Point-in-time fitness is not established (no vintage archive). Consequence: descriptions should not claim historical-vintage use. Next check: agency release calendars if vintage use is ever claimed. |
| Recheck triggers | A feed shape change (the publisher notes these first on its /api page), agency methodology changes, or a broken endpoint. |
