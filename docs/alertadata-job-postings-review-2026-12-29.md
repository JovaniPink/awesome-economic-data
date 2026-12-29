# Alertadata Job Postings by Country: source review (2026-12-29)

Affiliation: submitted by the publisher, the Alertadata team (contact: soporte@alertadata.com).
Prepared with material AI assistance. Not an independent review.

## Alertadata Job Postings by Country

### Review scope and identity

| Field | Record |
| --- | --- |
| Review date and method | 2026-12-29; publisher self-review with material AI assistance. Not an independent review. |
| Publisher and canonical URL | Alertadata, <https://alertadata.com/datasets/job-postings-by-country>. |
| Existing catalog identity | Proposed new URL; creation date 2026-12-29 added in `catalog/resource-index.config.json`. |
| Scope and evidence | The dataset page <https://alertadata.com/datasets/job-postings-by-country>, the free samples page <https://alertadata.com/samples>, and the US free sample ZIP <https://alertadata.com/samples/alertadata-jobs-sample-us.zip> (CSV, JSON, field dictionary, README and licence). All checked 2026-12-29. The Hugging Face copy <https://huggingface.co/datasets/alertadata/job-postings-samples> and the Kaggle copy <https://www.kaggle.com/datasets/alertadata/employer-job-postings-sample-economic-calendar> were confirmed to return HTTP 200 but were not byte-compared. |

### Measurement contract

| Field | Record |
| --- | --- |
| Measure and evidence type | One row per open job posting published by an employer on its own career site or applicant tracking system (for example Greenhouse, Lever, Ashby, Workable, JazzHR, BambooHR). Observed postings, not hires, vacancies counted by a statistical office, or earnings. |
| Population and selection | Open postings from the employer career sites tracked by Alertadata. The dataset page states 887,244 active postings, 53,508 employer career sites and 154 ATS and career feeds on 2026-12-29. Not LinkedIn or Indeed, and not a census of all employers. The free sample is 1,200 rows: 300 picked at random for each of Spain, the United Kingdom, the United States and Latin America. |
| Units and transformations | Posting-level records. Salary columns (`salario_min`, `salario_max`, `salario_moneda`, `salario_periodo`) keep the published values; 105 of the 300 rows in the US sample carry a published salary. No aggregation, seasonal adjustment or smoothing. |
| Comparability and changes | Country assignment follows the posting location. In the US sample checked on 2026-12-29, 296 of 300 rows have `pais` = US; 4 rows list Canada, the United Kingdom, Georgia (US state abbreviation GE) or Taiwan as the primary country while also listing US locations. Coverage changes as career sites are added or removed. |

### Timing and vintage

| Field | Record |
| --- | --- |
| Reference period | `fecha_publicacion` is the publication date given by the source. In the US sample, 209 of 300 rows have a date (184 in 2026, 16 in 2025, 4 in 2024, 3 in 2023, 1 in 2022, 1 in 2021) and 91 say "not published by source". |
| Collection period | `visto_por_primera_vez` in the US sample ranges from 2026-12-03 to 2026-12-28; `ultima_vista` ranges from 2026-12-28 to 2026-12-29. |
| Publication and vintage | The sample README says "Snapshot of 29 December 2026". Samples are regenerated from the daily data; earlier snapshots are not archived at the same URL. |
| Retrieval date and observed coverage | 2026-12-29: US sample CSV with 300 rows and 19 columns. |
| Cadence and freshness limits | The dataset page describes the data feed as daily. The free sample is a snapshot, and a posting may have closed after the snapshot. |

### Access and artifact receipt

| Field | Record |
| --- | --- |
| Tested route and conditions | Samples page, then the US sample ZIP download. No login, key or payment for the samples. Full files on Gumroad and the live API on Apify are paid. |
| Retrieved artifact | `alertadata_jobs_sample_us.csv`, 300 rows. Columns: id, titulo, empresa, pais, pais_nombre, ciudad, region, paises, ubicacion_texto, salario_min, salario_max, salario_moneda, salario_periodo, fecha_publicacion, visto_por_primera_vez, ats, url, ultima_vista, activa. |
| Snapshot identity | ZIP: 63,616 bytes, SHA-256 `66111e39cdc0b2bf8d0bdceb069ff30bc052d6127a8c4a400b58d625c031bacd`. CSV: 108,409 bytes, SHA-256 `da9abc6d972edca5af947ea4fa3051a670973bd23673317a26cf91069d524172`. The URL is mutable. |
| Untested access | Full paid files, the paid API, and the Spain, UK and Latin America samples were not downloaded in this review. |

### Terms and interpretation limits

| Field | Record |
| --- | --- |
| License and terms evidence | The sample LICENSE.txt says "FREE SAMPLE LICENCE (not an open-data licence)" (checked 2026-12-29). |
| Reuse and attribution | The licence allows inspecting the sample, loading it in a spreadsheet or script, and using it to decide whether the full dataset or API is useful. It does not allow republishing the sample, or a substantial part of it, as one's own product, dataset or paid file. |
| Interpretation limits | Advertised openings from tracked career sites, not hiring volumes or earnings. Salary is missing when the employer does not publish it. Publication dates are missing for part of the rows. Country labels can reflect multi-location postings. |

### Catalog decision and follow-up

| Field | Record |
| --- | --- |
| Catalog action | Proposed: add to Labor & Hiring as a posting-level source of advertised job openings, labeled as a commercial publisher with a free evaluation sample. |
| Unresolved checks | Independent check of the career sites behind individual rows; share of employers covered by country; history of earlier snapshots. |
| Recheck triggers | Change of sample licence, change of columns, or the sample download becoming unavailable. |
