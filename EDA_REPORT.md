# Exploratory Data Analysis Report

**Scope:** read-only exploration of connected Power BI Desktop model **SecondEarth**, using the supplied dataset frozen **2026-11-15**. DAX results were executed through Power BI Modeling MCP on 2026-12-09; no source, model or report edits were made.

## Model, grain and counts

| Table | Rows | Grain |
|---|---:|---|
| FactPlanet | 6,470 | One catalogue planet per row; 6,470 distinct PlanetKeys and names. |
| DimStar | 4,862 | One host star/system record per StarKey; 4,862 distinct StarKeys and StarNames. |
| DimDiscovery | 139 | One discovery method/facility/telescope/mission combination per DiscoveryKey. |
| DimYear | 35 | One discovery year per Year with Decade and Era labels. |
| RefSolarSystem | 8 | One Solar System planet per row, including Earth; disconnected and excluded from exoplanet counts. |

`FactPlanet` relates many-to-one, single-direction to DimStar, DimDiscovery and DimYear. A fourth active date-variation relationship connects SnapshotDate to an auto-generated hidden local date table. The relationship list reports four active relationships. Metadata/list queries indicate no measures and no calculated columns in the five requested tables. The connected model additionally contains two hidden auto date tables with seven calculated date hierarchy columns apiece. Distinct-count and row-count equality is consistent with unique planet keys/names and star keys/names, but the explicit duplicate-group query returned blank totals; duplicate-group result is unresolved. Unmatched-key queries using RELATED/LOOKUPVALUE likewise returned blank totals; unmatched-key counts remain unresolved.

## Census findings

### Discovery history and methods

There are 6,470 discoveries from 1992 through 2026. Decade counts: 1990s 30; 2000s 375; 2010s 3,691; 2020s 2,374. Discovery-year spikes include 2014 (872) and 2016 (1,504), which may reflect batch confirmation/publication effects and should not be read as discovery-rate measurements. Discovery method totals: Transit 4,799 (74.2%), Radial Velocity 1,205, Microlensing 294, Imaging 98, Transit Timing Variations 29, Eclipse Timing Variations 17, Orbital Brightness Modulation 9, Pulsar Timing 8, Astrometry 8, Pulsation Timing Variations 2, Disk Kinematics 1. Mission counts: Kepler 2,787, TESS 1,026, K2 550, Ground-based 2,038, Other space 69. Largest facilities: Kepler (2,787), TESS (1,026), K2 (550), Multiple Observatories (355), La Silla (311), Keck (194), KMTNet (149), SuperWASP (122), OGLE (112), HATSouth (73).

### Planet and host characteristics

Size classes: Super-Earth/mini-Neptune 2,517 (2,516 radius-basis, 1 mass-only), Gas giant 2,218 (2,176 radius-basis, 42 mass-only), Rocky 1,207, Neptune-like 513, Too small 8, Unknown 7. HZ status is Too hot 5,248 (including 23 partly in zone), Unknown 637, Too cold 397 (including 10 partly in zone), and In zone 188 (163 entirely in zone and 25 partly in zone). The best-estimate “In zone” category is not identical to robust full-range inclusion.

Host spectral classes: G 2,049 stars/2,793 planets; K 1,281/1,742; F 884/1,125; M 309/449; blank string 297/309; A 25/28; B 14/19; O 3/5. Distances among host records range 4.24–27,723.26 light-years, median 1,219.41 ly; 355 host stars are under 100 ly, 2,679 are at least 1,000 ly. Planet radius median is 2.864 Earth radii (range 0.3098–87.2059); mass median 9.32 Earth masses (range 0.02–12,651.5); period median 10.641 days (range 0.0907–402,000,000 days); eccentricity median 0, range 0–0.95. Counts: 3,302 periods under 10 days, 2,155 from 10–100 days, 353 from 100–365 days, 660 at least 365.25 days. Radius counts: 282 under 1 Earth radius, 1,566 from 1–2, 2,128 from 2–4, 2,494 at least 4.

### Candidate analysis

The model-defined baseline yields **21 candidates**. Thus all candidates fit the requested maximum of 25. Criteria are the existing `IsBaselineCandidate` definition (star has HZ edges, best estimate is in the zone, size class is rocky); score is the existing 0–1 `EarthSimilarity` (blending size and starlight); this report does not devise a new score. Candidate confidence: High 3 (Kepler-1649 c, Kepler-1229 b, Kepler-62 f), Medium 9, Low 9. Three baseline candidates are flagged controversial: Kepler-186 f (0.615, Medium), GJ 667 C e (0.599, Low), GJ 667 C f (0.764, Low).

The TOPN query returned all 21 rows, but its order was not descending by EarthSimilarity, so it cannot certify rank. Returned high scores include TOI-700 d (0.925), Kepler-1649 c and GJ 3378 b (0.897), LP 890-9 c (0.885), GJ 1002 b (0.860), Wolf 1069 b (0.849), Proxima Cen b and TRAPPIST-1 e (0.845), Kepler-442 b (0.822), Kepler-1652 b (0.821), GJ 1061 d (0.816), TOI-715 b (0.793), GJ 667 C f (0.764), Kepler-1229 b (0.750), Kepler-62 f (0.735), TRAPPIST-1 f (0.677), Teegarden’s Star c (0.659), Kepler-186 f (0.615), GJ 667 C e (0.599), GJ 1002 c (0.581), TRAPPIST-1 g (0.575). The full 21-row output was returned in the MCP result; candidate evidence details are summarized in `INSIGHTS.md`.

Only three candidates have radius, mass and insolation all labelled measured: TRAPPIST-1 e, f, g; none has High confidence. High similarity can coexist with Low confidence: GJ 3378 b (0.897), GJ 1002 b (0.860), Wolf 1069 b (0.849), and Proxima Cen b (0.845) are examples, each with Estimated radius. Several high-similarity candidates have partly-in-zone HZ uncertainty or upper-limit/estimated masses. Keep model confidence and measurement provenance visible alongside similarity.

## Missingness and uncertainty

Among 6,470 planets: radius missing 50 (0.77%, consistent with `RadiusSource=Missing`); mass 31 (0.48%, `MassSource=Missing`); insolation 596 (9.21%, `InsolationSource=Missing`); equilibrium temperature 540 (8.35%); orbital period 356 (5.50%); eccentricity 1,070 (16.54%); EarthSimilarity 635 (9.81%). Among stars, distance missing 28/4,862 (0.58%); temperature 297 (6.11%, also `HZModelRange=No star temperature`); age 1,282 (26.37%). Candidate data: radius/mass/insolation/similarity returned no missing rows; equilibrium temperature missing 2/21, eccentricity 5/21. A DAX `ISBLANK` count on candidate confidence returned blank; use the confidence category summary instead.

Missingness varies by method. Microlensing: 292/294 insolation and 282/294 period missing; Imaging: 72/98 period and 70/98 eccentricity missing; Transit: 650/4,799 eccentricities missing but only 1 radius missing; Radial Velocity: 37/1,205 radius missing and 1 mass missing. Small method groups have unstable percentages. Some DAX missing-count expressions returned blank cells for some fields/categories that were complete or zero-missing; do not infer missingness from blank result cells. Percentages above are arithmetic from successful counts.

Source provenance: radius measured 4,871, estimated 1,544, missing 50, lower limit 5. Mass measured 3,167, estimated 3,034, upper limit 225, lower limit 13, missing 31. MassType: Mass 2,495; M-R relationship 3,034; Msini 926; Msin(i)/sin(i) 15. Insolation measured 5,874, missing 596. Bounds are signed offsets from central estimates: upper fields are positive-direction allowances; lower fields are stored negative. Both upper and lower values are available for 4,491 radius, 3,128 mass, 4,781 insolation, 5,614 period, 1,953 eccentricity, and 2,772 temperature rows; star-temperature bounds exist on 4,319 stars; distance bounds on 4,747. Missing bound cells are not assumed to be zero uncertainty. `HZCertainty` describes whether the full starlight range is inside the HZ; `RockyCertainty` describes whether the radius range remains within 0.5–1.6 Earth radii. `HZModelRange`: Within 4,503; No star temperature 297; Outside model range 44; Extrapolated 18.

Exact zero eccentricity is valid and occurs in 4,234 planets. The equality-to-zero tests for other columns may conflate BLANK with zero under DAX semantics; zero-versus-missing classification for those fields is unresolved and should not be inferred from those test outputs.

## Solar System reference

The disconnected reference contains Mercury, Venus, Earth, Mars, Jupiter, Saturn, Uranus and Neptune. It provides period, orbital distance, radius/mass in Earth units, eccentricity, equilibrium temperature, insolation, host-star temperature, HZ flux/status/position/certainty, size/rockiness labels, candidate flag and EarthSimilarity. Earth values: radius 1, mass 1, insolation 1, equilibrium temperature 254 K, period 365.26 days, eccentricity 0.017, EarthSimilarity 1. Use as an illustrative benchmark, never in exoplanet counts.

## Bias, limitations and recommendations

The 74.2% transit share and Kepler/TESS concentration reflect survey selection, transit geometry, cadence, target selection, detection thresholds, confirmation/publication pipelines and follow-up. Transit favors detectable size/period combinations; radial velocity favors mass-amplitude signals and nearby/brighter stars; microlensing and imaging have distinct sensitivities and often lack period/insolation. This is a qualitative interpretation, not a causal estimate. The catalogue is not a volume-complete sample; raw counts do not estimate occurrence or habitability prevalence.

Recommended native visuals: yearly/decadal bars or line with publication spikes annotated; method and mission bars; size/HZ stacked bars with certainty separated; host spectral-class counts and log-scaled distance histogram; log-scaled radius, mass and period distributions; method-by-missingness heatmap; candidate dot plot sorted by verified score with HZ/rocky uncertainty and confidence encoded separately. Label counts as catalogue discoveries and expose missing, estimated and limit provenance.
