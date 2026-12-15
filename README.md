# PANRISK open data

**Release 1.0.0.** Published after the PAIR partners were given notice of the release under the Consortium Agreement (section 8.4.2) and raised no objection. Each release is a git tag archived on Zenodo; see `CHANGELOG.md`.

PANRISK is the pandemic-risk platform of the EU-funded project PAIR (Pandemic Information to Support Rapid Response, Horizon Europe grant 101133191). This repository is the public component of the PAIR data infrastructure described in deliverable D8.1: a versioned, citable data package that documents the common data format read by the PANRISK models and holds the small amount of data the consortium may redistribute. The restricted PANPOC test data stay in the University of Copenhagen's secure facility (SIF) and are not here.

## What is in this repository

| Folder | Content | Owner | Licence |
|---|---|---|---|
| `schema/` | The PANRISK common data schema as JSON Schema, generated from the `panrisk_schema` data models (one file per record type; `schema/SOURCE.txt` names the version and commit of the package it was generated from, which the consortium holds in a private repository) | NOVODAN | CC BY 4.0 |
| `panpoc_fields/` | The field lists of the PANPOC data-entry templates for human samples (WP5) and animal and environmental samples (WP4), as in D8.1 appendices A.1 and A.2: field names, data groups and allowed values. No records | UCPH | CC BY 4.0, with UCPH's approval of the release |
| `data/ecdc/` | A small extract of ECDC COVID-19 surveillance data (archived national weekly series, EU/EEA) in the common format, with provenance and the changes made (`data/ecdc/PROVENANCE.md`) | ECDC (third party) | ECDC copyright policy: credit line and statement of changes required |
| `examples/` | Synthetic example rows for the main record types, generated from the schema. Every row is synthetic; none is a model result | NOVODAN | CC BY 4.0 |
| `DATASHEET.md` | The datasheet for this data package: motivation, composition, collection, uses, distribution, maintenance | NOVODAN | CC BY 4.0 |

## What is not in this repository, and why

- **No PANPOC test records and no personal data.** PANPOC results and their metadata are restricted data under the partners' data-sharing agreements and are held in the SIF database (D8.1). Aggregated PANPOC results are added here only when those agreements allow it.
- **No sequences and no data derived from GISAID.** GISAID data are available to registered GISAID users only and may not be redistributed. Where PANRISK publications rely on GISAID data they cite a GISAID EPI_SET identifier and acknowledge the originating and submitting laboratories. Sequences from PANPOC samples are deposited by the sequencing laboratories in a public archive (ENA) where the laboratory agrees; this repository then links to the accessions.
- **No copies of datasets that their providers already publish.** Sources that PANRISK reads from ECDC, WOAH, FAO, GBIF, Eurostat, Copernicus and others are linked in the datasheet, not mirrored. The ECDC extract here is a worked example of the common format, not a mirror.

## Format

Tables are published as CSV and as JSON Lines, both described by the JSON Schema in `schema/`. Every record carries its provenance: `source`, `licence`, `attribution` and `retrieved_at`. Sources whose terms do not permit redistribution are never exported.

## Releases and citation

Releases are git tags archived on Zenodo with a DOI. Cite the release you used; the DOI and the citation text are in `CITATION.cff`. Later releases follow refreshes of the extract and changes to the schema. Changes are listed in `CHANGELOG.md`.

## How the PANRISK platform uses the same format

The PANRISK ingest pipeline reads records in this format, validates them against the schema, loads them with idempotent inserts so that a repeated run adds no duplicates, and routes rejected records to an error table. The platform itself is available to authorised users, coordinated with the health and veterinary authorities; this repository is the public part of PANRISK.

## Licence

Content owned by the contributing partners is licensed under the Creative Commons Attribution 4.0 International licence (`LICENSE`). Third-party content keeps its own licence and conditions, stated per file and in `NOTICE.md`; it is not relicensed by this repository. When you reuse the ECDC extract, follow ECDC's credit line and the conditions in `data/ecdc/PROVENANCE.md`.

## Responsibility and contact

The University of Copenhagen (UCPH), coordinator of PAIR, is responsible for the PAIR public database. NOVODAN ApS, leader of the PANRISK work packages WP6 and WP8, prepares this repository and runs its releases. Questions and corrections: open an issue in this repository or write to the PAIR coordinator.

## Funding

Funded by the European Union (Horizon Europe, grant agreement 101133191, PAIR). Views and opinions expressed are those of the authors only and do not necessarily reflect those of the European Union or the European Health and Digital Executive Agency (HADEA). Neither the European Union nor the granting authority can be held responsible for them.
