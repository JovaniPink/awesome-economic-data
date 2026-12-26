# Source review: Trifecta Fear Gauge

Completed from the template in `docs/source-review-template.md`. One record for the
canonical URL below.

## Trifecta Fear Gauge

### Review scope and identity

| Field | Record |
| --- | --- |
| Review date and method | 2026-12-26; publisher self-review by Trifecta Signals (Sappen LLC) prepared with material AI assistance. Every figure below was read from the live endpoint on the review date. |
| Publisher and canonical URL | Trifecta Signals; https://trifectasignals.com/fear-gauge (data endpoint: https://trifectasignals.com/fear-gauge.json) |
| Existing catalog identity | Proposed new URL; this contribution adds an explicit creation date of 2026-12-26 on admission. |
| Scope and evidence | The full feed inspected on 2026-12-26: current reading, previous reading, six published component readings, and the recent and history arrays. Publisher documentation: https://trifectasignals.com/api and https://trifectasignals.com/fear-gauge, checked 2026-12-26. |

### Measurement contract

| Field | Record |
| --- | --- |
| Measure and evidence type | A composite indicator constructed by the publisher from U.S. market data (market prices and derived market statistics). It is a modeled composite, not an observed series. |
| Population and selection | The U.S. equity market as reflected in the feed's six published components: momentum, volatility, safe-haven demand, junk bond demand, breadth, and strength. |
| Units and transformations | An index from 0 (extreme fear) to 100 (extreme greed) with named zones. Component readings are published on the same 0-100 scale. The construction method (weights and formula) is not published by the publisher; this is the resource's main limitation and is stated in the catalog description. |
| Comparability and changes | History is served as a single current series. The publisher does not document a revision policy or method-change log for the gauge, so method breaks cannot be ruled out from public documentation. |

### Timing and vintage

| Field | Record |
| --- | --- |
| Reference period | Each U.S. market day; the feed states its basis as the daily close. |
| Collection period | Market data through each day's close. |
| Publication and vintage | Updated after every market close. No vintage archive is offered; history is the current series only. |
| Retrieval date and observed coverage | Retrieved 2026-12-26. Latest reading as of 2026-12-24: 54.89, zone Neutral; previous reading 48.31 on 2026-12-23. Recent and history arrays were present. |
| Cadence and freshness limits | Daily on market days. The 2026-12-24 latest date is consistent with the Christmas holiday on 2026-12-25. |

### Access and artifact receipt

| Field | Record |
| --- | --- |
| Tested route and conditions | Public HTTPS GET of the JSON endpoint; no authentication, account, or payment. The landing page https://trifectasignals.com/fear-gauge returned HTTP 200 on 2026-12-26. |
| Retrieved artifact | fear-gauge.json: a JSON object with gauge name, basis, value, zone, as-of date, previous value/date/zone, change, a components object with six named readings, and recent and history arrays of dated values and zones. |
| Snapshot identity | Mutable URL only; no immutable revision link or file hash was captured. |
| Untested access | The embed widgets and the MCP tool variant of the same gauge were not tested for this review. |

### Terms and interpretation limits

| Field | Record |
| --- | --- |
| License and terms evidence | Publisher's Basic Terms in the public-api README (https://github.com/trifectasignals/public-api), checked 2026-12-26: the data is free for any use, personal or commercial, provided as-is without warranty. |
| Reuse and attribution | The documented condition is a credit link ("Data: Trifecta Signals") to the feed's page. The documentation repository itself is all rights reserved, and no license is granted over the gauge's construction method, which is not published. |
| Interpretation limits | Not reproducible from public documentation, because the construction method is not published. Best used as a sentiment gauge alongside the published component readings, not as a benchmark index or a point-in-time research input. |

### Catalog decision and follow-up

| Field | Record |
| --- | --- |
| Catalog action | Add, proposed in the accompanying pull request, with the unpublished-method limitation stated in the catalog description. |
| Unresolved checks | Construction method and revision policy are not public (Unknown from public documentation). Consequence: the entry is framed as a sentiment gauge with a stated limitation rather than a transparent-methodology index. Next check: publisher documentation, if it is ever published. |
| Recheck triggers | A feed shape change (noted first on the publisher's /api page), a published methodology or revision policy, or a broken endpoint. |
