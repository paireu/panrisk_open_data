Every row in this folder is synthetic and none is a model result.

The rows are drawn with a fixed random seed from the pydantic models of the `panrisk_schema` package, so that readers can see the shape of PANRISK records. The numbers have no epidemiological meaning. Each row carries `is_synthetic = true` (CSV) or `"is_synthetic": true` (JSON Lines), and the identifiers are generated, not real. Areas are written as country or NUTS-style codes only to look familiar.

| Set | Model (schema file) | Rows | What a row is |
|---|---|---|---|
| `case_counts` | `CaseCountRecord` ([schema](../schema/CaseCountRecord.schema.json)) | 40 | A case-count observation for an area and a date |
| `risk_scores` | `SpilloverRiskScore` ([schema](../schema/SpilloverRiskScore.schema.json)) | 40 | A spillover risk score output record with provenance and an interval |
| `wp7_return` | `Wp7ReturnPayload` ([schema](../schema/Wp7ReturnPayload.schema.json)) | 40 | A WP7 return envelope (draft contract 0.2.0): variant spread block, forecast bundles, or both |

Each set is written twice, with the same rows: `<set>.csv` and `<set>.jsonl`.

## Notes on the formats

- JSON Lines files hold the model's own JSON, one object per line, plus `is_synthetic`.
- CSV files flatten one level: in `risk_scores.csv` the `provenance` object becomes `provenance_*` columns. Nested content (`explainability`, `variant_spread`, `forecasts`, `data_sources`, `gap_flags`) is a JSON string in one cell. An empty cell is a null.
- `wp7_return` rows are whole envelopes. A forecast quantile table is keyed by probability level (for example `"0.025"`).
- The staging models (`WeeklyEcologicalIndicator` among them) are used inside the PANRISK pipeline and are not exchanged with partners.

## Check

The generator validates every row against its model when it builds it, then reads both files back and validates them again. The same seed gives byte-identical files.
