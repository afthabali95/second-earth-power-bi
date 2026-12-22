# Data Quality Report

## Scope and safeguards

Read-only review of the live connected SecondEarth model and the supplied competition dataset frozen 2026-11-15. All numeric claims are from actual DAX query executions through Power BI Modeling MCP. Original CSVs, model and report were not changed. DAX blanks are reported as unresolved results, never silently converted to zero.

## Integrity and model audit

| Check | Result | Notes |
|---|---:|---|
| FactPlanet rows | 6,470 | Distinct PlanetKey and PlanetName each returned 6,470. |
| DimStar rows | 4,862 | Distinct StarKey and StarName each returned 4,862. |
| DimDiscovery / DimYear / RefSolarSystem | 139 / 35 / 8 | Grain by key/unique year / Solar System planet. |
| Relationships | 4 active | FactPlanet to DimStar, DimDiscovery, DimYear and hidden local date table; all one-direction many-to-one. |
| Measures | 0 | Measure metadata list returned zero. |
| Calculated columns in requested tables | 0 | Column metadata list returned none. Two hidden local date tables contain calculated hierarchy fields. |
| Duplicate keys/names | Unresolved | Distinct-count equality is suggestive, but explicit duplicate-group DAX produced blank totals. |
| Unmatched fact foreign keys | Unresolved | RELATED/LOOKUPVALUE aggregate queries produced blank totals, not numeric results. |

The requested fact grain is one planet record, not one star or system. DimStar is one star/system lookup record; discovery is one method/facility/telescope/mission combination; DimYear is one year; RefSolarSystem is an independent eight-row comparison table. No relationship to RefSolarSystem was returned.

## Missing values

| Field | Table | Missing | Denominator | Percent |
|---|---|---:|---:|---:|
| RadiusEarth | FactPlanet | 50 | 6,470 | 0.77% |
| MassEarth | FactPlanet | 31 | 6,470 | 0.48% |
| Insolation | FactPlanet | 596 | 6,470 | 9.21% |
| EquilibriumTempK | FactPlanet | 540 | 6,470 | 8.35% |
| OrbitalPeriodDays | FactPlanet | 356 | 6,470 | 5.50% |
| Eccentricity | FactPlanet | 1,070 | 6,470 | 16.54% |
| EarthSimilarity | FactPlanet | 635 | 6,470 | 9.81% |
| DistanceLy / DistancePc | DimStar | 28 | 4,862 | 0.58% |
| StarTempK | DimStar | 297 | 4,862 | 6.11% |
| StarAgeGyr | DimStar | 1,282 | 4,862 | 26.37% |

Source categories corroborate radius, mass and insolation missing counts: RadiusSource Missing 50; MassSource Missing 31; InsolationSource Missing 596. HZModelRange says No star temperature for 297 star rows. 21 baseline candidates: no missing radius/mass/insolation/similarity were reported, 2 missing equilibrium temperatures, 5 missing eccentricities. A candidate confidence blank-count query returned blank, although confidence category query returned 3 High, 9 Medium, 9 Low.

Method-specific examples: Microlensing has 292/294 missing insolation and 282/294 missing periods; Imaging 72/98 missing periods and 70/98 missing eccentricity; Transit 650/4,799 missing eccentricities and 1 missing radius; Radial Velocity 37/1,205 missing radii and 1 missing mass. For sparse method groups, proportions are unstable. Some grouped DAX `ISBLANK` counters returned null output values even where not all records were missing; such fields remain unresolved unless supported by source-category counts.

## Provenance and uncertainty bounds

| Provenance field/category | Count |
|---|---:|
| Radius measured / estimated / lower limit / missing | 4,871 / 1,544 / 5 / 50 |
| Mass measured / estimated / upper limit / lower limit / missing | 3,167 / 3,034 / 225 / 13 / 31 |
| Insolation measured / missing | 5,874 / 596 |
| MassType Mass / M-R relationship / Msini / Msin(i)/sin(i) | 2,495 / 3,034 / 926 / 15 |

Descriptions define each `Upper` and `Lower` field as a reasonable offset from the central field, with lower offsets stored negative. Both upper and lower bounds are present for 4,491 radius, 3,128 mass, 4,781 insolation, 5,614 period, 1,953 eccentricity, and 2,772 equilibrium-temperature rows. Star temperature bounds exist for 4,319 stars; distance bounds for 4,747. Treat bound availability as missing where either required bound is absent; do not infer zero error. Counts above were query-checked separately for upper and lower columns, which returned equal counts per measure.

`HZStatus` is best-estimate placement. `HZCertainty` describes the whole starlight uncertainty range: 163 planets entirely in zone and 25 partly in zone among HZ-status In zone. `RockyCertainty` describes whether the radius uncertainty range remains in the specified rocky interval. CandidateConfidence is an existing categorical model output, not a direct substitute for source provenance.

## Missing versus zero

Blank measurements represent absent data. Source labels distinguish measured, estimated, upper/lower limits and missing. An exact eccentricity of zero is valid and occurs in 4,234 planets. The DAX equality operator can coerce BLANK in comparisons, and tests such as `[Insolation]=0` yielded counts identical to missing counts. Consequently zero counts for radius, mass, insolation, temperature, period or similarity are not established by those tests. Do not equate missing uncertainties with zero error.

## Model, data and tool limitations

The DAX duplicate-group query initially failed due to invalid `CURRENTGROUP()` use; corrected alternatives returned blank aggregation results. Unmatched-key checks also returned blank totals. A TOPN query returned all 21 candidate rows but output order did not descend by projected score; rank is not validated. Some grouped blank checks returned nulls. These queries are not presented as successful numeric findings. The active model is a Desktop instance; no refresh or write operation was issued. The data snapshot date query confirmed 2026-11-15.

## Recommended follow-up validation

Use a DAX query pattern that returns grouped key counts as detail rows and inspect the actual rows, then explicitly count duplicates/unmatched values from those rows. For candidate ordering, order the unprojected FactPlanet table by EarthSimilarity before projection or sort the returned result client-side, then re-execute and observe ascending/descending order. Export a small subset with blank status using `ISBLANK` plus `COALESCE`-safe flags to resolve valid zeros. No DAX measures were created or modified.
