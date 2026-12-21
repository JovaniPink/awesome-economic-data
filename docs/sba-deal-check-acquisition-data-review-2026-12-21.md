# SBA Deal Check Acquisition Lending Data source review

Prepared by the dataset maintainer (@SohaibAli9, SBA Deal Check) with material AI assistance for [issue #48](https://github.com/JovaniPink/awesome-economic-data/issues/48). Affiliation is disclosed: this is a secondary CC0 1.0 aggregation over official U.S. SBA 7(a) FOIA public records, not an official SBA publication.

## SBA Deal Check Acquisition Lending Data

### Review scope and identity

| Field | Record |
| --- | --- |
| Review date and method | 2026-12-21; direct retrieval of the landing page, methodology page, and all six CSV endpoints over public HTTPS, verified against the underlying SBA 7(a) FOIA snapshot (`asof_260930`). Material AI assistance was used. |
| Publisher and canonical URL | SBA Deal Check (Sohaib Ali); <https://sbadealcheck.com/acquisition-data>. Methodology: <https://sbadealcheck.com/acquisition-data/methodology>. Maintained by @SohaibAli9 (disclosed in issue #48). |
| Existing catalog identity | Proposed new canonical URL (`https://sbadealcheck.com/acquisition-data`), creation date `2026-12-21` recorded in `catalog/resource-index.config.json`. |
| Scope and evidence | Inspected <https://sbadealcheck.com/acquisition-data>, <https://sbadealcheck.com/acquisition-data/methodology>, <https://sbadealcheck.com/acquisition-data/charge-offs-by-industry>, <https://sbadealcheck.com/acquisition-data/lender-rankings>, <https://sbadealcheck.com/acquisition-data/approvals-by-state>, and all six direct CSV downloads (`lenders.csv`, `small.csv`, `states.csv`, `industries.csv`, `loan-sizes.csv`, `state-charge-offs.csv`) on 2026-12-21. |

### Measurement contract

| Field | Record |
| --- | --- |
| Measure and evidence type | Observed administrative SBA 7(a) loan approvals filtered strictly to `BusinessAge = 'Change of Ownership'`, aggregated into six reproducible summary tables with zero borrower PII. |
| Population and selection | Derived from official U.S. SBA 7(a) FOIA records (`asof_260930`, 53,355 raw Change-of-Ownership rows since December 8, 2017; 48,902 noncancelled rows after excluding 4,453 `CANCLD` rows). Active window covers 13,526 approvals across 891 lenders from October 1, 2024 through September 30, 2026 (including 8,228 loans <= $1M across 775 lenders). Seasoned charge-off tables cover 20,546 FY 2018 to FY 2021 loans in `P I F`, `PIF`, `EXEMPT`, or `CHGOFF` status; industry table requires `n >= 100` (41 industries) and state table requires `n >= 10` (52 states/territories, suppressing GU and VI). |
| Units and transformations | Loan counts (integers), gross approved loan amounts in nominal U.S. dollars (not inflation-adjusted), and reported charge-off counts. Geography is grouped by project state rather than lender headquarters. No seasonal adjustment or smoothing is applied. |
| Comparability and changes | Active approvals include 2,413 `COMMIT` rows (undisbursed commitments) alongside disbursed loans, so approval counts do not establish closings. Seasoned FY 2018 to FY 2021 charge-offs are lower-bound snapshots because 8,898 of 20,546 loans remain `EXEMPT` (active/open or otherwise not charged off/paid in full) as of 2026-09-30. SBA 7(a) loans do not represent all small-business acquisitions. |

### Timing and vintage

| Field | Record |
| --- | --- |
| Reference period | Active approval tables: `2024-10-01` through `2026-09-30` (approval date). Seasoned charge-off tables: FY 2018 through FY 2021 approvals evaluated for reported status as of `2026-09-30`. |
| Collection period | Administrative records compiled quarterly by the U.S. Small Business Administration in the 7(a) FOIA dataset (`asof_260930`). |
| Publication and vintage | Snapshot `2026-09-30` (`asof_260930`), published December 2026; archival snapshot archived on Zenodo (<https://doi.org/10.5281/zenodo.25167887>). |
| Retrieval date and observed coverage | Checked 2026-12-21; all six CSV endpoints returned HTTP 200 with matching `as_of = 2026-09-30` columns and verified row counts (`891`, `775`, `53`, `41`, `4`, `52`). |
| Cadence and freshness limits | Quarterly updates aligned to SBA FOIA releases; web pages and CSV downloads are mutable between quarterly releases, whereas Zenodo releases provide immutable snapshots. |

### Access and artifact receipt

| Field | Record |
| --- | --- |
| Tested route and conditions | Public HTTPS GET requests with zero login, API key, or paywall. |
| Retrieved artifact | Six UTF-8 CSV files (`lenders.csv` 891 rows, `small.csv` 775 rows, `states.csv` 53 rows, `industries.csv` 41 rows, `loan-sizes.csv` 4 rows, `state-charge-offs.csv` 52 rows) plus methodology documentation at `/acquisition-data/methodology`. |
| Snapshot identity | Archival DOI `10.5281/zenodo.25167887`; live CSV parity verified on 2026-12-21 against `SohaibAli9/sba-acquisition-data` `MANIFEST.json`. |
| Untested access | Future quarterly updates beyond `asof_260930` have not yet occurred. |

### Terms and interpretation limits

| Field | Record |
| --- | --- |
| License and terms evidence | Underlying SBA FOIA files are U.S. Government Works; all six aggregate CSV tables are dedicated to the public domain under CC0 1.0 (<https://creativecommons.org/publicdomain/zero/1.0/>), verified on <https://sbadealcheck.com/acquisition-data> on 2026-12-21. |
| Reuse and attribution | Unrestricted reuse under CC0 1.0; users should retain the `as_of` date, `COMMIT` caveat, and `EXEMPT` share caveat when citing aggregates. |
| Interpretation limits | Approvals do not prove closings (`COMMIT` share is explicit), SBA 7(a) acquisitions exclude conventional/cash deals, and `EXEMPT` loans in FY 2018 to FY 2021 could still default later. |

### Catalog decision and follow-up

| Field | Record |
| --- | --- |
| Catalog action | Add one entry under `Regional Economic Modeling Data` directly alongside `SBA 7(a) and 504 Public Data`, linking the canonical landing page and methodology as requested in issue #48. Inclusion remains subject to maintainer review. |
| Unresolved checks | Quarterly update continuity will be verified on the next SBA FOIA release (`asof_261231`). |
| Recheck triggers | Next quarterly SBA FOIA release, schema or suppression-threshold change, or canonical URL change. |
