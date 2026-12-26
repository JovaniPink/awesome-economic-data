# Source review: Trifecta Inflation Categories

Completed from the template in `docs/source-review-template.md`. One record for the
canonical URL below.

## Trifecta Inflation Categories

### Review scope and identity

| Field | Record |
| --- | --- |
| Review date and method | 2026-12-26; publisher self-review by Trifecta Signals (Sappen LLC) prepared with material AI assistance. Every figure below was read from the live endpoint on the review date. |
| Publisher and canonical URL | Trifecta Signals; https://trifectasignals.com/inflation-rate (data endpoint: https://trifectasignals.com/inflation-categories.json) |
| Existing catalog identity | Proposed new URL; this contribution adds an explicit creation date of 2026-12-26 on admission. |
| Scope and evidence | The full feed inspected on 2026-12-26: headline and core CPI-U plus eight major categories, generated 2026-12-25. The feed names its source as the U.S. Bureau of Labor Statistics, Consumer Price Index for All Urban Consumers (CPI-U), retrieved from FRED, Federal Reserve Bank of St. Louis. Publisher documentation: https://trifectasignals.com/api, checked 2026-12-26. |

### Measurement contract

| Field | Record |
| --- | --- |
| Measure and evidence type | Observed official price indexes (BLS CPI-U), republished. The 1-month and 12-month percent changes are arithmetic computed by the publisher from the published index levels and rounded to two decimals; they are not separate observations. |
| Population and selection | All urban consumers (CPI-U), as defined by BLS. Categories are the eight BLS major groups carried in the feed, with expenditure weights as of 2025-12 (Housing 44.469%). |
| Units and transformations | Index levels; category indexes are seasonally adjusted, the headline all-items index is not seasonally adjusted, as stated in the feed's notes. Percent changes are computed from the published levels. |
| Comparability and changes | A republication of official CPI, not an independent price collection. BLS definitions and seasonal factors govern comparability; the publisher adds no series of its own. |

### Timing and vintage

| Field | Record |
| --- | --- |
| Reference period | Monthly; the latest index month observed in the feed is 2026-11 (for example, Housing index 363.636, +0.38% 1-month, +3.64% 12-month). |
| Collection period | By BLS; not applicable to the publisher beyond retrieval from FRED. |
| Publication and vintage | Monthly, following the BLS release. The feed carries current published levels; no vintage archive is offered. |
| Retrieval date and observed coverage | Retrieved 2026-12-26; headline, core, and eight category records returned. |
| Cadence and freshness limits | Monthly. The feed's generated date (2026-12-25) and latest index month (2026-11) are consistent with the BLS release lag. |

### Access and artifact receipt

| Field | Record |
| --- | --- |
| Tested route and conditions | Public HTTPS GET of the JSON endpoint; no authentication, account, or payment. The landing page https://trifectasignals.com/inflation-rate returned HTTP 200 on 2026-12-26. |
| Retrieved artifact | inflation-categories.json: a JSON object with source, basis, weights date, notes, headline and core records, and a categories array of eight records, each with name, FRED series ID, seasonal-adjustment flag, weight percent, index level and month, and 1-month and 12-month percent changes with their as-of months. |
| Snapshot identity | Mutable URL only; no immutable revision link or file hash was captured. |
| Untested access | Individual FRED series pages were not re-fetched for this review; the feed's own source statement and series IDs are the evidence recorded. |

### Terms and interpretation limits

| Field | Record |
| --- | --- |
| License and terms evidence | Publisher's Basic Terms in the public-api README (https://github.com/trifectasignals/public-api), checked 2026-12-26: the data is free for any use, personal or commercial, provided as-is. The underlying CPI data is a U.S. government work published by BLS. |
| Reuse and attribution | The documented condition is a credit link ("Data: Trifecta Signals") to the feed's page. The documentation repository itself is all rights reserved. |
| Interpretation limits | Adds access convenience, not new measurement. Anyone needing authoritative values or vintages should use BLS or FRED directly. |

### Catalog decision and follow-up

| Field | Record |
| --- | --- |
| Catalog action | Add, proposed in the accompanying pull request. |
| Unresolved checks | Series-level agreement with FRED was not re-verified series by series in this review; the consequence is that the description claims republication, not verification. Next check: spot-check series IDs against FRED. |
| Recheck triggers | A feed shape change (noted first on the publisher's /api page), BLS methodology or seasonal-factor revisions, or a broken endpoint. |
