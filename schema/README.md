# PANRISK common data schema (JSON Schema)

JSON Schema (draft 2020-12) for every public model of the `panrisk_schema` package,
generated from the pydantic models by NOVODAN's schema export script, which is not part of
this release. Do not edit these files by hand; change the pydantic models and export again. The source commit is in `SOURCE.txt`.

| Model | Kind | File | Version | Purpose |
|---|---|---|---|---|
| `SpilloverFeatureVector` | model | [SpilloverFeatureVector.schema.json](SpilloverFeatureVector.schema.json) | package 0.1.0 | Assembled model input for one lineage, area and week |
| `TemporalFeatures` | model | [TemporalFeatures.schema.json](TemporalFeatures.schema.json) | package 0.1.0 | Time-related features inside the feature vector |
| `SpatialFeatures` | model | [SpatialFeatures.schema.json](SpatialFeatures.schema.json) | package 0.1.0 | Spatial features inside the feature vector |
| `GenomicFeatures` | model | [GenomicFeatures.schema.json](GenomicFeatures.schema.json) | package 0.1.0 | Genomic features inside the feature vector |
| `EcologicalFeatures` | model | [EcologicalFeatures.schema.json](EcologicalFeatures.schema.json) | package 0.1.0 | Wild-bird and ecological features inside the feature vector |
| `ClimateFeatures` | model | [ClimateFeatures.schema.json](ClimateFeatures.schema.json) | package 0.1.0 | Climate features inside the feature vector |
| `TradeFeatures` | model | [TradeFeatures.schema.json](TradeFeatures.schema.json) | package 0.1.0 | Livestock trade features inside the feature vector |
| `SpilloverRiskScore` | model | [SpilloverRiskScore.schema.json](SpilloverRiskScore.schema.json) | package 0.1.0 | Spillover risk score output record with provenance and confidence interval |
| `ModelProvenance` | model | [ModelProvenance.schema.json](ModelProvenance.schema.json) | package 0.1.0 | Reproducibility fields carried by every model output |
| `ExplainabilitySnapshot` | model | [ExplainabilitySnapshot.schema.json](ExplainabilitySnapshot.schema.json) | package 0.1.0 | Feature-importance and IRAT explanation attached to a score |
| `IratBreakdown` | model | [IratBreakdown.schema.json](IratBreakdown.schema.json) | package 0.1.0 | Score and evidence for one WHO IRAT risk element |
| `CaseCountRecord` | model | [CaseCountRecord.schema.json](CaseCountRecord.schema.json) | package 0.1.0 | One reported case-count observation for an area and date |
| `PeakRegion` | model | [PeakRegion.schema.json](PeakRegion.schema.json) | package 0.1.0 | Area with the highest recent case count |
| `CaseSummaryResponse` | model | [CaseSummaryResponse.schema.json](CaseSummaryResponse.schema.json) | package 0.1.0 | Summary of recent case counts across areas |
| `GeoJSONFeatureProperties` | model | [GeoJSONFeatureProperties.schema.json](GeoJSONFeatureProperties.schema.json) | package 0.1.0 | Map-layer properties attached to each area feature |
| `RiskTier` | literal | [RiskTier.schema.json](RiskTier.schema.json) | package 0.1.0 | Risk tier labels: low, medium, high, critical, unknown |
| `Wp7SpilloverSignal` | model | [Wp7SpilloverSignal.schema.json](Wp7SpilloverSignal.schema.json) | contract 1.0.0 | Spillover signal handed from WP6 to WP7 (contract 1.0.0) |
| `Pathogen` | enum | [Pathogen.schema.json](Pathogen.schema.json) | package 0.1.0 | Pathogens covered: H5N1, H1N1, SARS-CoV-2 |
| `HostType` | enum | [HostType.schema.json](HostType.schema.json) | package 0.1.0 | Host categories for an observation |
| `ScoreType` | enum | [ScoreType.schema.json](ScoreType.schema.json) | package 0.1.0 | Kind of score: spillover_irat, epidemic_spread, combined |
| `DataSource` | enum | [DataSource.schema.json](DataSource.schema.json) | package 0.1.0 | Controlled list of data sources |
| `DataGapReason` | enum | [DataGapReason.schema.json](DataGapReason.schema.json) | package 0.1.0 | Reason a feature value is missing or imputed |
| `AdminLevel` | enum | [AdminLevel.schema.json](AdminLevel.schema.json) | package 0.1.0 | NUTS administrative level, 0 (country) to 3 |
| `IratElement` | enum | [IratElement.schema.json](IratElement.schema.json) | package 0.1.0 | The ten WHO IRAT risk elements |
| `Wp7ReturnPayload` | model | [Wp7ReturnPayload.schema.json](Wp7ReturnPayload.schema.json) | contract 0.2.0 | WP7 return envelope: version, variant spread block, forecast bundles |
| `VariantSpreadSignal` | model | [VariantSpreadSignal.schema.json](VariantSpreadSignal.schema.json) | contract 0.2.0 | One-week-ahead variant spread block (country level) |
| `VariantSpreadRow` | model | [VariantSpreadRow.schema.json](VariantSpreadRow.schema.json) | contract 0.2.0 | One country and variant row: introduction risk or relative growth |
| `ForecastBundle` | model | [ForecastBundle.schema.json](ForecastBundle.schema.json) | contract 0.2.0 | Case and Rt projection for one area and pathogen |
| `ForecastPoint` | model | [ForecastPoint.schema.json](ForecastPoint.schema.json) | contract 0.2.0 | One forecast week with quantiles |

Version: `contract X.Y.Z` is the version the module declares for its payloads
(`schema_version` field). `package X.Y.Z` is the version of the `panrisk_schema` package.
A breaking change to a contract is a MAJOR bump with four weeks' notice to its consumers.

Models marked internal staging in the purpose column are used inside the PANRISK
pipeline and are listed because the package exports them; they are not exchanged
with partners.
