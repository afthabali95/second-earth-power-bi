# EDA Key and Relationship Validation

**Scope:** Read-only validation against the connected Power BI Desktop model `SecondEarth` on 2026-12-09. The current MCP connection `PBIDesktop-SecondEarth-64824` was reused. No semantic-model, report, or source changes were made.

## Results

All three DAX queries below executed successfully and returned numeric values. No validation query failed.

| Check | Observed result | Conclusion |
|---|---:|---|
| FactPlanet rows | 6,470 | Baseline row count. |
| Distinct PlanetKey | 6,470 | With 6,470 rows and zero blank keys, confirmed duplicate PlanetKey count is 0. |
| Distinct PlanetName | 6,470 | With 6,470 rows and zero blank names, confirmed duplicate PlanetName count is 0. |
| Blank PlanetKey / PlanetName | 0 / 0 | Confirmed no blank primary keys/names. |
| DimStar rows | 4,862 | Baseline row count. |
| Distinct StarKey | 4,862 | With 4,862 rows and zero blank StarKeys, confirmed duplicate StarKey count is 0. |
| Blank DimStar StarKey | 0 | Confirmed no blank StarKey primary keys. |
| Blank FactPlanet StarKey / DiscoveryKey / DiscoveryYear | 0 / 0 / 0 | Confirmed no blank foreign keys. |
| Distinct unmatched StarKey / DiscoveryKey / DiscoveryYear values | 0 / 0 / 0 | Confirmed no unmatched nonblank foreign-key values against DimStar[StarKey], DimDiscovery[DiscoveryKey], and DimYear[Year], respectively. |

Here, “duplicate count” is established by row count minus distinct count after independently confirming there are no blanks. Foreign-key EXCEPT checks compare distinct, nonblank key values, so their results are counts of distinct unmatched values, not counts of fact rows.

## Successful DAX queries and observed results

### FactPlanet key uniqueness and blanks

```DAX
EVALUATE
ROW(
 "Rows", COALESCE(COUNTROWS('FactPlanet'), 0),
 "DistinctPlanetKey", COALESCE(DISTINCTCOUNT('FactPlanet'[PlanetKey]), 0),
 "DistinctPlanetName", COALESCE(DISTINCTCOUNT('FactPlanet'[PlanetName]), 0),
 "BlankPlanetKey", COALESCE(CALCULATE(COUNTROWS('FactPlanet'), ISBLANK('FactPlanet'[PlanetKey])), 0),
 "BlankPlanetName", COALESCE(CALCULATE(COUNTROWS('FactPlanet'), ISBLANK('FactPlanet'[PlanetName])), 0)
)
```

Observed row: `Rows=6470`, `DistinctPlanetKey=6470`, `DistinctPlanetName=6470`, `BlankPlanetKey=0`, `BlankPlanetName=0`.

### DimStar key uniqueness and blanks

```DAX
EVALUATE
ROW(
 "Rows", COALESCE(COUNTROWS('DimStar'), 0),
 "DistinctStarKey", COALESCE(DISTINCTCOUNT('DimStar'[StarKey]), 0),
 "BlankStarKey", COALESCE(CALCULATE(COUNTROWS('DimStar'), ISBLANK('DimStar'[StarKey])), 0)
)
```

Observed row: `Rows=4862`, `DistinctStarKey=4862`, `BlankStarKey=0`.

### FactPlanet foreign-key blanks and unmatched values

```DAX
EVALUATE
ROW(
 "FactRows", COALESCE(COUNTROWS('FactPlanet'), 0),
 "BlankStarFK", COALESCE(CALCULATE(COUNTROWS('FactPlanet'), ISBLANK('FactPlanet'[StarKey])), 0),
 "BlankDiscoveryFK", COALESCE(CALCULATE(COUNTROWS('FactPlanet'), ISBLANK('FactPlanet'[DiscoveryKey])), 0),
 "BlankYearFK", COALESCE(CALCULATE(COUNTROWS('FactPlanet'), ISBLANK('FactPlanet'[DiscoveryYear])), 0),
 "UnmatchedStarFK", COALESCE(COUNTROWS(EXCEPT(DISTINCT(SELECTCOLUMNS(FILTER('FactPlanet', NOT ISBLANK('FactPlanet'[StarKey])), "K", 'FactPlanet'[StarKey])), DISTINCT(SELECTCOLUMNS('DimStar', "K", 'DimStar'[StarKey])))), 0),
 "UnmatchedDiscoveryFK", COALESCE(COUNTROWS(EXCEPT(DISTINCT(SELECTCOLUMNS(FILTER('FactPlanet', NOT ISBLANK('FactPlanet'[DiscoveryKey])), "K", 'FactPlanet'[DiscoveryKey])), DISTINCT(SELECTCOLUMNS('DimDiscovery', "K", 'DimDiscovery'[DiscoveryKey])))), 0),
 "UnmatchedYearFK", COALESCE(COUNTROWS(EXCEPT(DISTINCT(SELECTCOLUMNS(FILTER('FactPlanet', NOT ISBLANK('FactPlanet'[DiscoveryYear])), "K", 'FactPlanet'[DiscoveryYear])), DISTINCT(SELECTCOLUMNS('DimYear', "K", 'DimYear'[Year])))), 0)
)
```

Observed row: `FactRows=6470`, `BlankStarFK=0`, `BlankDiscoveryFK=0`, `BlankYearFK=0`, `UnmatchedStarFK=0`, `UnmatchedDiscoveryFK=0`, `UnmatchedYearFK=0`.

## Execution status

Each query returned exactly one row with `isTruncated=false`; execution times were 15 ms, 88 ms, and 44 ms, respectively. All reported zeros are confirmed query results, not blank output cells or inferred zeroes.

## Radius and orbital-period distributions

Read-only distribution queries were executed against `FactPlanet` using the existing `PBIDesktop-SecondEarth-64824` connection. Every nonmissing value is assigned to one half-open range; `ISBLANK` is checked explicitly and missing measurements are returned as their own category. `COALESCE` ensures category counts are returned as numeric zero rather than blank if a category has no rows.

### RadiusEarth distribution

| Bin (Earth radii) | Count |
|---|---:|
| Missing | 50 |
| < 1 | 232 |
| 1 to < 2 | 1,566 |
| 2 to < 4 | 2,128 |
| >= 4 | 2,494 |
| **Total** | **6,470** |

The missing count matches the expected 50. The earlier unfiltered `< 1` count of 282 included those 50 missing values under DAX comparison semantics; the corrected nonmissing `< 1` count is 232.

```DAX
EVALUATE
UNION(
 ROW("Bin","Missing","Count",COALESCE(CALCULATE(COUNTROWS('FactPlanet'),FILTER('FactPlanet',ISBLANK('FactPlanet'[RadiusEarth]))),0)),
 ROW("Bin","< 1 R_earth","Count",COALESCE(CALCULATE(COUNTROWS('FactPlanet'),FILTER('FactPlanet',NOT ISBLANK('FactPlanet'[RadiusEarth]) && 'FactPlanet'[RadiusEarth] < 1)),0)),
 ROW("Bin","1 to < 2 R_earth","Count",COALESCE(CALCULATE(COUNTROWS('FactPlanet'),FILTER('FactPlanet',NOT ISBLANK('FactPlanet'[RadiusEarth]) && 'FactPlanet'[RadiusEarth] >= 1 && 'FactPlanet'[RadiusEarth] < 2)),0)),
 ROW("Bin","2 to < 4 R_earth","Count",COALESCE(CALCULATE(COUNTROWS('FactPlanet'),FILTER('FactPlanet',NOT ISBLANK('FactPlanet'[RadiusEarth]) && 'FactPlanet'[RadiusEarth] >= 2 && 'FactPlanet'[RadiusEarth] < 4)),0)),
 ROW("Bin",">= 4 R_earth","Count",COALESCE(CALCULATE(COUNTROWS('FactPlanet'),FILTER('FactPlanet',NOT ISBLANK('FactPlanet'[RadiusEarth]) && 'FactPlanet'[RadiusEarth] >= 4)),0))
)
ORDER BY [Bin]
```

Observed result: 5 rows, successful, not truncated, 46 ms. The bin counts sum to 6,470.

### OrbitalPeriodDays distribution

| Bin (days) | Count |
|---|---:|
| Missing | 356 |
| < 10 | 2,946 |
| 10 to < 100 | 2,155 |
| 100 to < 365.25 | 353 |
| >= 365.25 | 660 |
| **Total** | **6,470** |

The missing count matches the expected 356. The earlier unfiltered `< 10` count of 3,302 included those 356 missing values under DAX comparison semantics; the corrected nonmissing `< 10` count is 2,946. The bins are contiguous and disjoint at 10, 100, and 365.25 days.

```DAX
EVALUATE
UNION(
 ROW("Bin","Missing","Count",COALESCE(CALCULATE(COUNTROWS('FactPlanet'),FILTER('FactPlanet',ISBLANK('FactPlanet'[OrbitalPeriodDays]))),0)),
 ROW("Bin","< 10 days","Count",COALESCE(CALCULATE(COUNTROWS('FactPlanet'),FILTER('FactPlanet',NOT ISBLANK('FactPlanet'[OrbitalPeriodDays]) && 'FactPlanet'[OrbitalPeriodDays] < 10)),0)),
 ROW("Bin","10 to < 100 days","Count",COALESCE(CALCULATE(COUNTROWS('FactPlanet'),FILTER('FactPlanet',NOT ISBLANK('FactPlanet'[OrbitalPeriodDays]) && 'FactPlanet'[OrbitalPeriodDays] >= 10 && 'FactPlanet'[OrbitalPeriodDays] < 100)),0)),
 ROW("Bin","100 to < 365.25 days","Count",COALESCE(CALCULATE(COUNTROWS('FactPlanet'),FILTER('FactPlanet',NOT ISBLANK('FactPlanet'[OrbitalPeriodDays]) && 'FactPlanet'[OrbitalPeriodDays] >= 100 && 'FactPlanet'[OrbitalPeriodDays] < 365.25)),0)),
 ROW("Bin",">= 365.25 days","Count",COALESCE(CALCULATE(COUNTROWS('FactPlanet'),FILTER('FactPlanet',NOT ISBLANK('FactPlanet'[OrbitalPeriodDays]) && 'FactPlanet'[OrbitalPeriodDays] >= 365.25)),0))
)
ORDER BY [Bin]
```

Observed result: 5 rows, successful, not truncated, 29 ms. The bin counts sum to 6,470.

## Uncertainty-offset availability, sign, and physical bounds

Read-only queries used the existing connection `PBIDesktop-SecondEarth-64824`. Availability categories are mutually exclusive: both offsets present, exactly one present, or neither present. All 18-row query results returned numeric counts, were not truncated, and summed to 6,470 for each catalogue field or 21 for each candidate field.

### Full catalogue availability

| Measure | Both offsets | Only one | Neither |
|---|---:|---:|---:|
| Radius | 4,491 | 0 | 1,979 |
| Mass | 3,128 | 0 | 3,342 |
| Insolation | 4,781 | 0 | 1,689 |
| Orbital period | 5,614 | 0 | 856 |
| Eccentricity | 1,953 | 0 | 4,517 |
| Equilibrium temperature | 2,772 | 0 | 3,698 |

### Baseline candidate availability (21 candidates)

| Measure | Both offsets | Only one | Neither |
|---|---:|---:|---:|
| Radius | 12 | 0 | 9 |
| Mass | 12 | 0 | 9 |
| Insolation | 21 | 0 | 0 |
| Orbital period | 21 | 0 | 0 |
| Eccentricity | 10 | 0 | 11 |
| Equilibrium temperature | 17 | 0 | 4 |

### Signed offset convention

The supplied [DATA_DICTIONARY.md](/C:/Users/Ali/Downloads/earth2_csv/DATA_DICTIONARY.md) and TMDL column comments define each `Upper` offset as the amount above its central estimate and each `Lower` offset as the amount below it, stored as a negative number. Across all six measures, the query found **0 negative upper offsets** and **0 positive lower offsets**. Thus every present offset follows the documented sign convention. Zero offsets were not treated as sign violations.

### Physical-range checks

The following checks treated radius, mass, insolation, orbital period, and temperature as nonnegative quantities, and eccentricity as `[0,1)`. These are checks on central values and uncertainty endpoints; they do not assert undocumented uncertainty formulas. The bounds are evaluated as central value plus the corresponding signed offset when both are nonblank.

| Measure | Negative central values | Lower endpoint below physical minimum | Upper endpoint at/above physical maximum |
|---|---:|---:|---:|
| Radius | 0 | 5 below 0 | Not applicable |
| Mass | 0 | 6 below 0 | Not applicable |
| Insolation | 0 | 5 below 0 | Not applicable |
| Orbital period | 0 | 0 below 0 | Not applicable |
| Eccentricity | 0 outside `[0,1)` | 49 below 0 | 0 at/above 1 |
| Equilibrium temperature | 0 | 5 below 0 | Not applicable |

The counts identify uncertainty intervals that extend into physically unavailable values, not negative or otherwise invalid central measurements. The 49 eccentricity lower endpoints extend below 0; no eccentricity upper endpoint reaches 1. No planet central value failed the checked domain ranges.

### Supplied model-field definitions

Inspected the imported column descriptions in `FactPlanet.tmdl` and the supplied data dictionary. These are descriptive definitions; no calculation expression or classification thresholds are documented for these imported fields:

- `CandidateConfidence`: High, Medium, or Low for baseline candidates; blank otherwise. No High/Medium/Low decision rules are supplied.
- `HZCertainty`: whether the full starlight uncertainty range is inside the habitable zone.
- `RockyCertainty`: whether the radius uncertainty range remains within 0.5–1.6 Earth radii.
- `EarthSimilarity`: a 0–1 score blending size and starlight, with Earth = 1; blank if either input is missing. Correction (2026-12-22): the formula is on the starter's Data Dictionary page and is quoted in `METHODOLOGY.md`.

Observed baseline-candidate category counts from a successful DAX query (7 rows, 65 ms): CandidateConfidence High 3, Medium 9, Low 9; HZCertainty Entirely in zone 14, Partly in zone 7; RockyCertainty Entirely rocky size 19, Partly rocky size 2.

### DAX execution notes

Availability was checked with two successful DAX queries: one returned the 18 combinations of six measures by three offset-availability states over all FactPlanet rows; the other applied `FILTER('FactPlanet','FactPlanet'[IsBaselineCandidate]=TRUE())` and returned the same 18 combinations for the baseline candidates. The state predicates were `NOT ISBLANK(Upper) && NOT ISBLANK(Lower)` for both, `ISBLANK(Upper) <> ISBLANK(Lower)` for exactly one, and `ISBLANK(Upper) && ISBLANK(Lower)` for neither, wrapped in `COALESCE(COUNTROWS(FILTER(...)),0)`.

The sign/domain query executed successfully and returned 25 rows in 98 ms. For each measure it counted `Upper < 0`, `Lower > 0`, and invalid central/lower endpoints; for eccentricity it additionally counted central values outside `[0,1)` and upper endpoints `>= 1`. All checked values were guarded with explicit `NOT ISBLANK` predicates. Results are tabulated above.

The first category-summary DAX attempt failed with `Query (5, 90) Function SUMMARIZECOLUMNS expects a column name as argument number 4.` It produced no results and was not used. A corrected query executed successfully and returned the 7 category rows stated above (65 ms).
