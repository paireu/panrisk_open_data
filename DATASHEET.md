# Datasheet for the PANRISK open data package

This datasheet follows the structure of "Datasheets for Datasets" (Gebru et al., 2021): motivation, composition, collection, preprocessing, uses, distribution, maintenance. It is updated with every release.

## 1. Motivation

**Why was the data package created?** The PAIR project (Horizon Europe grant 101133191) builds PANPOC, a point-of-care diagnostic for respiratory viruses, and PANRISK, a platform that estimates the risk of zoonotic influenza spillover and epidemic spread. The project's Description of Action asks for a public database that puts data from existing public sources into one common format readable by the PANRISK models, and that holds the shareable PANPOC results. This package is that public component. The restricted PANPOC data live in the University of Copenhagen's secure facility (SIF), described in deliverable D8.1.

**Who created it and who funds it?** NOVODAN ApS (WP6 and WP8 lead) prepares it; the University of Copenhagen (coordinator) is responsible for the public database. Funding: European Union, Horizon Europe.

## 2. Composition

**What does an instance represent?** A record in the PANRISK common format: an observation (for example a weekly case count for a country and pathogen, or an animal outbreak event), a model output (a risk score for an area and week), or a contract envelope between work packages. The record types and their fields are defined in `schema/`.

**What is included in this release?**

| Part | Instances | Real or synthetic |
|---|---|---|
| Common data schema | One JSON Schema file per record type | Definitions, no data |
| PANPOC field lists (D8.1 A.1 and A.2) | 26 human-sample fields, 27 animal and environmental fields, with allowed values | Definitions, no records |
| ECDC extract | Archived ECDC COVID-19 national weekly case counts, 30 EU/EEA countries, 104 ISO weeks; details in `data/ecdc/PROVENANCE.md` | Real, third party, reused under ECDC's copyright policy with the required credit line |
| Examples | 20 to 50 rows per record type | Synthetic, generated from the schema with a fixed seed |

**Is there personal data?** No. The package holds no individual-level records, no sample identifiers and no PANPOC results.

**Is anything missing on purpose?** Yes. No sequences, no GISAID-derived data (licence), no PANPOC records (data-sharing agreements), no mirrors of provider datasets (duplication). See the README.

**Known errors or limitations.** The PANPOC field lists reproduce D8.1 as issued by UCPH, including its code lists; corrections follow UCPH's next version of D8.1. The ECDC extract is an archived, filtered sample (2020 to 2022), not a current surveillance series; use the provider for analysis.

## 3. Collection process

**Schema.** Exported from the `panrisk_schema` package (pydantic models) by NOVODAN's schema export script; the source commit is recorded in `schema/SOURCE.txt`.

**PANPOC field lists.** Transcribed from D8.1 appendices A.1 and A.2 (field name, data group, expected entry or allowed values). Released with UCPH's written approval.

**ECDC extract.** Retrieved from the ECDC open data source named in `data/ecdc/PROVENANCE.md`, at the date and time recorded there. ECDC archived that dataset in October 2022, so the extract is a fixed historical sample; a current surveillance series (ECDC ERVISS) is planned for a later release. ECDC's copyright policy sets the credit line and requires changes to be stated.

**Examples.** Generated from the schema by a NOVODAN script with a fixed random seed and validated against the models before writing. They carry `is_synthetic = true`.

## 4. Preprocessing

The ECDC extract is filtered (countries, period, indicator), reshaped to the common record layout and given provenance columns. No values are changed. The changes are listed in `data/ecdc/PROVENANCE.md` as ECDC's licence requires. The schema and the field lists are not transformed beyond export and transcription.

## 5. Uses

**Intended uses.** Understanding the PANRISK common format; building or testing readers and writers of that format; citing the data infrastructure of PAIR; checking what PANRISK does and does not redistribute.

**Uses to avoid.** Treating the synthetic examples as observations or model results. Treating the ECDC extract as a complete or current surveillance series. Inferring PANPOC performance from the field lists, which contain no results.

## 6. Distribution

GitHub repository `paireu/panrisk_open_data`; releases archived on Zenodo with a DOI. Licence: CC BY 4.0 for content owned by the contributing partners; third-party content under its own licence, stated per file. Prior notice of the release was given to all PAIR partners under section 8.4.2 of the Consortium Agreement.

## 7. Maintenance

Maintained by NOVODAN on behalf of the PAIR consortium during the project; the Description of Action places the long-term maintenance of the public database with the coordinator. New releases follow refreshes of the extract and changes to the schema; each is a new tag with a new DOI and a `CHANGELOG.md` entry. Corrections: open an issue in the repository.
