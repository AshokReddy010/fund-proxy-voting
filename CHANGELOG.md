# Changelog

## 1.1.0 (23 December 2026)

- Lint with ruff in CI; dependency ranges bounded by major version, so a new major release cannot change results
  unnoticed.
- Dependency audits with pip-audit, CodeQL static analysis and weekly Dependabot updates; a security policy that
  records the one accepted Pillow advisory and why it does not apply.
- CI runs on pull requests and on main, with read-only permissions and current GitHub Actions.

## 1.0.0 (October 2026)

First release.

- Three reporting years of SEC Form N-PX filings: 73.8 million votes from 12,416 funds, modelled and tested with
  dbt on DuckDB.
- Environmental and social proposals labelled, with a language-model labelling step evaluated against a gold set.
- Findings on ESG-named funds against their siblings and fund houses; an interactive explorer on GitHub Pages.
- Curated tables published to BigQuery with a row-count audit, a second dbt project for reporting, and a public
  dashboard; a monthly incremental refresh.
