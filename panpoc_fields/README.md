# PANPOC data-entry field lists

Two CSV files reproduce the field lists of the PANPOC data-entry templates, as published in PAIR deliverable D8.1 (appendices A.1 and A.2) by the University of Copenhagen. They describe the structure of the restricted PANPOC database; they contain no records.

| File | Template | Fields |
|---|---|---|
| `human_samples_wp5.csv` | Human samples (WP5) | 26 |
| `animal_environmental_samples_wp4.csv` | Animal and environmental samples (WP4) | 27 |

Columns: `data_group`, `field`, `expected_entry_or_allowed_values`. Code lists are reproduced as written in D8.1, including labels that D8.1 itself marks for later reconciliation; corrections follow UCPH's next version of the deliverable. Dates in the templates use dd/mm/yyyy; the PANRISK common format uses ISO 8601 and ISO 3166-1 alpha-2 country codes, and the ingest adapter maps between the two.

Owner: UCPH. Licence: CC BY 4.0, released with UCPH's written approval under the PAIR Consortium Agreement.
