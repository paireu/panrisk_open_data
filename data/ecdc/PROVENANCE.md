# Provenance of the ECDC extract

Files: `ecdc_covid19_weekly_cases_eueea.csv` and `ecdc_covid19_weekly_cases_eueea.jsonl` (the same rows in two formats).

## Source

| Item | Value |
|---|---|
| Source name | ECDC COVID-19 open data, national daily cases EU/EEA (ECDC open data portal, file `nationalcasedeath_eueea_daily_ei`) |
| Data URL | https://opendata.ecdc.europa.eu/covid19/nationalcasedeath_eueea_daily_ei/csv/data.csv |
| Dataset page | https://www.ecdc.europa.eu/en/publications-data/data-daily-new-cases-covid-19-eueea-country |
| Retrieved (UTC) | 2026-11-25T23:26:04Z |
| SHA-256 of the downloaded file | `e4284d407423ea79bf55ee7cd5d4f83da8dd0761319dee3d58b5ecea29003d15` |
| Which source this is | The ECDC open data COVID-19 file. It is not a Surveillance Atlas export: the Atlas documents a manual export in its web interface and has no download endpoint a script can use. |
| Coverage of the source file | Daily rows to 2022-10-26. ECDC archived this dataset in October 2022 and states it is no longer updated, so a new run returns the same weeks. |

## Licence and credit

Licence recorded on every row: ECDC copyright policy, <https://www.ecdc.europa.eu/en/copyright>. ECDC licenses the material it owns under CC BY 4.0 (<https://creativecommons.org/licenses/by/4.0/>) and permits reuse of the third-party data in its databases on two conditions: the credit line below, and a statement of any changes. This extract meets both.

Credit line required by ECDC (https://www.ecdc.europa.eu/en/copyright, checked 25 November 2026 (UTC)), to be given in every scientific output that uses these data:

> Dataset provided by ECDC based on data provided by public health authorities, scientific institutes or health care providers in the relevant reporting countries and/or by WHO.

The dataset page refers to ECDC's copyright policy rather than naming a licence for the dataset itself; the conditions above are therefore the ones this extract follows, and it is not relicensed under CC BY 4.0 by this repository.

## Changes made to the source data

This extract is adapted from the source. The changes:

1. Filtering: kept the 30 EU/EEA countries in the file (all rows have continent Europe); kept the cases column only (the deaths column and the population column are dropped); kept the most recent 104 complete ISO weeks, 2020-W44 to 2022-W42 (week starts 2020-10-26 to 2022-10-17).
2. Reshaping: daily rows summed to ISO weeks (Monday to Sunday) per country. `days_reported` is the number of daily rows with a value in that week; 152 country-weeks have fewer than 7. Weeks with no daily value are left out.
3. Renaming and recoding: country is ISO 3166-1 alpha-2 derived from the alpha-3 column (ECDC's own code for Greece, EL, becomes GR); `indicator` is the label `SARSCoV2Positive`, the name the PANRISK ingest connector gives this series; `week` is the ISO week label, `week_start` its Monday.
4. Values are as reported, not corrected. 93 daily rows have an empty cases cell in the source and are not counted. 2 country-weeks have a negative weekly sum (reporting corrections in the source).
5. Added columns: `unit`, `source`, `licence`, `attribution`, `retrieved_at`.

The extract is not a surveillance product and carries no PANRISK model output.

## Content

| Item | Value |
|---|---|
| Countries (30) | AT, BE, BG, CY, CZ, DE, DK, EE, ES, FI, FR, GR, HR, HU, IE, IS, IT, LI, LT, LU, LV, MT, NL, NO, PL, PT, RO, SE, SI, SK |
| Weeks | 2020-W44 to 2022-W42 |
| Indicator | `SARSCoV2Positive` (reported COVID-19 cases, weekly count) |
| Rows | 3111 |
| Columns | country, week, week_start, indicator, value, unit, days_reported, source, licence, attribution, retrieved_at |

## Reproduce

The extract was produced by a NOVODAN script that is not part of this release. To reproduce it, download the file named under Source, keep the 104 complete ISO weeks ending 2022-W42, and apply the changes listed above.
