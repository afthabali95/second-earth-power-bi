# Evidence-backed Insights

**Scope:** 10 findings based on actual DAX executions against the read-only SecondEarth model. DAX snippets are the actual successful query forms or the relevant portion of each executed query. No external data or inference beyond the supplied catalogue is used.

## 1. Transit dominates the catalogue

- **Finding:** Transit is the dominant discovery method.
- **Evidence:** 4,799 of 6,470 planets (74.2%) use Transit; Radial Velocity is next at 1,205.
- **DAX:** `EVALUATE SUMMARIZECOLUMNS(DimDiscovery[DiscoveryMethod],"N",COUNTROWS(FactPlanet)) ORDER BY [N] DESC`
- **Interpretation:** Catalogue composition is shaped by detection coverage and method-specific sensitivity.
- **Limitation:** Counts are not occurrence rates and do not adjust for detection completeness.
- **Visualization:** Horizontal method bar chart with counts and shares.
- **Page:** The Census.

## 2. Kepler era publication counts have major spikes

- **Finding:** Recorded yearly counts peak in 2016, with a large 2014 value.
- **Evidence:** 2016 has 1,504; 2014 has 872. Decade totals are 1990s 30, 2000s 375, 2010s 3,691, 2020s 2,374.
- **DAX:** `EVALUATE SUMMARIZECOLUMNS(DimYear[Year],DimYear[Decade],DimYear[Era],"Discoveries",COUNTROWS(FactPlanet)) ORDER BY DimYear[Year]`
- **Interpretation:** Publication/confirmation batches and mission pipelines likely contribute to spikes.
- **Limitation:** Publication year is not necessarily observing or first-detection year; no causal breakdown is available.
- **Visualization:** Annual column chart with decade banding and annotation for spikes.
- **Page:** The Census.

## 3. Kepler and TESS account for a large mission share

- **Finding:** Named missions are heavily represented.
- **Evidence:** Kepler 2,787; TESS 1,026; K2 550; Ground-based 2,038; Other space 69.
- **DAX:** `EVALUATE SUMMARIZECOLUMNS(DimDiscovery[Mission],"N",COUNTROWS(FactPlanet))`
- **Interpretation:** Mission output shapes the available host and planet population.
- **Limitation:** Mission assignment and discovery facility may be categorical classifications, not exposure-adjusted survey yields.
- **Visualization:** Mission bar chart; separate ground-based and space categories.
- **Page:** The Census.

## 4. Most recorded planets fall outside the best-estimate habitable zone

- **Finding:** The model assigns 188 planets In zone, versus thousands Too hot or Too cold.
- **Evidence:** Too hot 5,248; Too cold 397; In zone 188; Unknown 637. Of the 188 in-zone, 163 are entirely in-zone across starlight uncertainty and 25 partly in-zone.
- **DAX:** `EVALUATE SUMMARIZECOLUMNS(FactPlanet[HZStatus],FactPlanet[HZCertainty],"N",COUNTROWS(FactPlanet))`
- **Interpretation:** The HZ field describes modeled irradiation relative to modeled star-zone edges.
- **Limitation:** HZ placement is not evidence of habitability or life; stellar/planetary atmosphere and model limitations apply.
- **Visualization:** Status bars subdivided by HZCertainty.
- **Page:** The Census and The Shortlist.

## 5. Radius-based classes dominate and the sample is not Earth-sized overall

- **Finding:** Super-Earth/mini-Neptune and gas giant categories dominate.
- **Evidence:** Super-Earth/mini-Neptune 2,517; gas giant 2,218; rocky 1,207; Neptune-like 513; radius median 2.864 Earth radii.
- **DAX:** `EVALUATE SUMMARIZECOLUMNS(FactPlanet[SizeClass],FactPlanet[SizeBasis],"N",COUNTROWS(FactPlanet))`; `EVALUATE ROW("Radius p50",MEDIAN(FactPlanet[RadiusEarth]))`
- **Interpretation:** Only a minority of recorded planets fall in the model's Rocky class.
- **Limitation:** Radius classes depend on measurement provenance and uncertainty; mass-only classifications are distinct (43 total).
- **Visualization:** Size-class bar chart split by SizeBasis plus a log-radius histogram.
- **Page:** The Census.

## 6. The planet distributions are strongly skewed

- **Finding:** Short periods and large values coexist with extreme long-period/mass tails.
- **Evidence:** Median period 10.64 days, range 0.0907–402,000,000 days; median mass 9.32 Earth masses, range 0.02–12,651.5; median radius 2.864 Earth radii, range 0.3098–87.2059.
- **DAX:** `EVALUATE ROW("Radius p50",MEDIAN(FactPlanet[RadiusEarth]),"Mass p50",MEDIAN(FactPlanet[MassEarth]),"Period p50",MEDIAN(FactPlanet[OrbitalPeriodDays]),...)`
- **Interpretation:** Median and log scales are more useful than arithmetic mean or linear-axis summaries.
- **Limitation:** Missingness and heterogeneous measurement methods affect observed distributions; extremes should be checked for provenance.
- **Visualization:** Log-scale histograms/box plots with missing counts.
- **Page:** The Census.

## 7. Host-star records are concentrated at large distances and G/K types

- **Finding:** G and K classes have the most recorded hosts/planets; typical recorded host distance is far beyond nearby-star samples.
- **Evidence:** G 2,049 stars/2,793 planets; K 1,281/1,742; median distance 1,219.41 ly; 2,679 of 4,862 stars are at least 1,000 ly.
- **DAX:** `EVALUATE SUMMARIZECOLUMNS(DimStar[SpectralClass],"Stars",DISTINCTCOUNT(DimStar[StarKey]),"Planets",COUNTROWS(FactPlanet))`; `EVALUATE ROW("Star distance ly median",MEDIAN(DimStar[DistanceLy]),...)`
- **Interpretation:** Survey target selection and brightness/distance limits influence the catalogue.
- **Limitation:** 297 spectral class values are blank strings and 28 distances are missing; counts are not volume-normalized.
- **Visualization:** Spectral-class columns and log-scaled distance histogram with explicit unknown bar.
- **Page:** The Census.

## 8. Missingness is method-dependent

- **Finding:** Microlensing and imaging records have substantially more missing period/irradiation-related fields than transit records.
- **Evidence:** Microlensing: 292/294 insolation and 282/294 period missing; Imaging: 72/98 period and 70/98 eccentricity missing; Transit: 1/4,799 radius missing and 650/4,799 eccentricity missing.
- **DAX:** `EVALUATE SUMMARIZECOLUMNS(DimDiscovery[DiscoveryMethod],"N",COUNTROWS(FactPlanet),"InsolationMissing",COUNTROWS(FILTER(FactPlanet,ISBLANK(FactPlanet[Insolation]))),"PeriodMissing",COUNTROWS(FILTER(FactPlanet,ISBLANK(FactPlanet[OrbitalPeriodDays]))),...)`
- **Interpretation:** Discovery techniques yield different sets of measurable parameters.
- **Limitation:** Some grouped missing counters returned blank for zero/complete categories; listed nonblank counts and source data evidence only. Tiny groups are unstable.
- **Visualization:** Method-by-field missingness heatmap with denominator and percentage.
- **Page:** The Census.

## 9. Baseline shortlist has 21 entries, with confidence split evenly between Medium and Low

- **Finding:** Only 21 records satisfy the existing baseline candidate flag; confidence distribution is 3 High, 9 Medium, 9 Low.
- **Evidence:** Candidate DAX filter returns 21 rows. Baseline definition: star HZ edges available, planet best estimate in HZ and Rocky.
- **DAX:** `EVALUATE SUMMARIZECOLUMNS(FactPlanet[CandidateConfidence],"N",COUNTROWS(FILTER(FactPlanet,FactPlanet[IsBaselineCandidate]=TRUE())))`
- **Interpretation:** Model baseline criteria produce a shortlist under the 25-candidate cap.
- **Limitation:** Existing confidence is not a probability; rank-order query returned rows in a non-descending order and does not validate rank.
- **Visualization:** Ranked table/dot plot only after corrected score ordering is executed and observed; show confidence independently.
- **Page:** The Shortlist.

## 10. Highest similarity and stronger measurement evidence do not always coincide

- **Finding:** Several highly similar baseline candidates have Low confidence and estimated radius; only three candidates have measured radius, mass and insolation together.
- **Evidence:** GJ 3378 b similarity 0.897, GJ 1002 b 0.860, Wolf 1069 b 0.849 and Proxima Cen b 0.845 are Low confidence with estimated radii. TRAPPIST-1 e/f/g are the three with measured radius+mass+insolation; none is High confidence. Three candidates are controversial: Kepler-186 f (0.615, Medium), GJ 667 C e (0.599, Low), GJ 667 C f (0.764, Low).
- **DAX:** `EVALUATE TOPN(25,SELECTCOLUMNS(FILTER(FactPlanet,FactPlanet[IsBaselineCandidate]=TRUE()),"Planet",FactPlanet[PlanetName],"Score",FactPlanet[EarthSimilarity],"Confidence",FactPlanet[CandidateConfidence],"RadiusSource",FactPlanet[RadiusSource],"MassSource",FactPlanet[MassSource],"InsolationSource",FactPlanet[InsolationSource]),[Score],DESC)` and `EVALUATE ROW("Candidates measured radius+mass+insol",COUNTROWS(FILTER(FactPlanet,FactPlanet[IsBaselineCandidate]=TRUE()&&FactPlanet[RadiusSource]="Measured"&&FactPlanet[MassSource]="Measured"&&FactPlanet[InsolationSource]="Measured")))`
- **Interpretation:** Keep similarity, uncertainty certainty, source category and controversy visible as separate fields; do not treat score as certainty.
- **Limitation:** Existing EarthSimilarity blends size/starlight and may use estimated inputs; the executed TOPN output was not actually sorted descending despite the query expression.
- **Visualization:** Candidate evidence table or dot plot with source and certainty markers, after validating score sort.
- **Page:** The Shortlist.

## Additional note on reference values

The disconnected RefSolarSystem query returned eight planets. Earth is radius 1, mass 1, insolation 1, equilibrium temperature 254 K, period 365.26 days, eccentricity 0.017 and similarity 1. These provide scale/context only and must not enter census totals.
