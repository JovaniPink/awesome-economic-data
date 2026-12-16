# AGENTS.md

## Purpose

This repository is a curated economic-data catalog. The README is the product; the validator and hosted workflow protect its structure without pretending to review external sources.

## Canonical commands

```sh
python3 -m unittest discover -s tests -v
python3 scripts/validate_readme.py README.md
python3 scripts/build_resource_index.py --check
python3 scripts/check_link_policy.py --base-ref origin/main
```

The validation code uses only the Python standard library and supports Python 3.11 or newer.

## Catalog contract

- Keep `## Contents` as the first level-two section and in the same order as the catalog sections.
- Do not include `Contributing` or `Footnotes` in Contents.
- Use HTTPS resource URLs.
- Format catalog entries as `- [Name](URL) - Description.` with an uppercase description and a terminal period.
- List a canonical resource URL once, in its strongest category.
- Distinguish observed data, modeled estimates, market prices, forecasts, and anecdotal or company-specific proxies.
- Keep `catalog/resources.v1.json` synchronized with the README. Stable resource identifiers are derived from canonical URLs; changing a URL creates a new evidence identity.
- Do not treat a repository-structure review as a catalog-wide source recency review.

## Evidence boundary

A passing validator proves local Markdown structure, anchors, relative links, URL uniqueness, and entry formatting. It does not prove that an external URL responds, that a source remains current, or that its methodology, license, and access terms are unchanged. Those claims require source-by-source review.

## Working rules

- Prefer official publishers, primary datasets, documented methodologies, and maintained canonical sources.
- Exclude affiliate links, referral links, one-time news stories, and promotional submissions without distinct research value.
- Label indirect, modeled, company-specific, and anecdotal signals accurately.
- Run both canonical commands before opening or updating a pull request.
- Do not change the repository license without explicit owner approval.

## Resource creation metadata

- Record an explicit ISO calendar date for each new canonical URL in `catalog/resource-index.config.json` under `creationDates`; regenerate the index afterward. Missing dates fail generation instead of inheriting the historical projection date.
- Preserve recorded dates for existing identities. Creation metadata does not establish retrieval, dataset vintage, publisher publication date or independent source review.
