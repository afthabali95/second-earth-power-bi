# Data Dictionary

## Source and model

Dataset snapshot: **2026-11-15**. The DAX row counts below reflect the connected SecondEarth Power BI Desktop model inspected on 2026-12-09. Field types are the connected model metadata types (`Int64`, `Double`, `String`, `Boolean`, `DateTime`). Descriptions are from semantic-model metadata. Grain is stated at table level.

| Table | Rows | Grain |
|---|---:|---|
| FactPlanet | 6,470 | One exoplanet record per catalogue planet. |
| DimStar | 4,862 | One host star/system record per StarKey. |
| DimDiscovery | 139 | One discovery method/facility/telescope/mission combination. |
| DimYear | 35 | One discovery year. |
| RefSolarSystem | 8 | One Solar System planet; disconnected reference. |

## FactPlanet

| Column | Type | Meaning / unit |
|---|---|---|
| PlanetKey | Int64 | Unique planet key. |
| PlanetName | String | Catalogue name; letter after star name is discovery order, not position. |
| StarKey | Int64 | Key to DimStar. |
| DiscoveryKey | Int64 | Key to DimDiscovery. |
| DiscoveryYear | Int64 | Publication year of discovery. |
| PlanetLetter | String | Letter assigned within system. |
| IsControversial | Boolean | Whether astronomers have questioned whether the planet is real. |
| OrbitalPeriodDays | Double | Orbital period in days; Earth 365.25. |
| OrbitalPeriodDaysUpper / Lower | Double | Positive upper / negative lower uncertainty offsets for period. |
| OrbitDistanceAU | Double | Average star distance in AU; Earth-Sun distance 1. |
| OrbitDistanceAUUpper / AULower | Double | Positive upper / negative lower offsets for orbital distance. |
| RadiusEarth | Double | Planet radius in Earth radii; Earth 1. |
| RadiusEarthUpper / Lower | Double | Positive upper / negative lower radius offsets. |
| RadiusSource | String | Measured, Estimated, upper/lower limit, or Missing provenance category. |
| MassEarth | Double | Mass in Earth masses; often a minimum mass, see MassType. |
| MassEarthUpper / Lower | Double | Positive upper / negative lower mass offsets. |
| MassType | String | Mass, minimum mass (`Msini`), or mass estimated from radius (`M-R relationship`), among supplied categories. |
| MassSource | String | Measured, Estimated, Upper limit, Lower limit, or Missing. |
| Eccentricity | Double | Orbital eccentricity; 0 circular, near 1 highly elongated; Earth 0.017. |
| EccentricityUpper / Lower | Double | Positive upper / negative lower eccentricity offsets. |
| Insolation | Double | Received starlight relative to Earth, Earth 1. |
| InsolationUpper / Lower | Double | Positive upper / negative lower insolation offsets. |
| InsolationSource | String | Measured or Missing in the connected data. |
| EquilibriumTempK | Double | Approximate no-atmosphere equilibrium temperature in kelvin; Earth about 255 K. |
| EquilibriumTempKUpper / Lower | Double | Positive upper / negative lower temperature offsets. |
| SnapshotDate | DateTime | Date of frozen data snapshot; observed 2026-11-15. |
| HZStatus | String | Best-estimate habitable-zone status: Too hot, In zone, Too cold or Unknown. |
| HZPosition | Double | 0 = hot edge, 1 = cold edge; below 0 too hot, above 1 too cold; Earth 0.09. |
| HZCertainty | String | Whether full starlight uncertainty range is inside the HZ. |
| SizeBasis | String | Basis for SizeClass: Radius, Mass only, or None. |
| SizeClass | String | Too small, Rocky, Super-Earth / mini-Neptune, Neptune-like, Gas giant or Unknown. |
| RockyCertainty | String | Whether radius uncertainty range remains within rocky 0.5–1.6 Earth radii. |
| IsBaselineCandidate | Boolean | Star has HZ edges, planet is best-estimate In zone and Rocky. |
| CandidateConfidence | String | High, Medium or Low for baseline candidates; blank otherwise. |
| EarthSimilarity | Double | 0–1 score blending size and starlight; Earth 1; blank if either input missing. |

## DimStar

| Column | Type | Meaning / unit |
|---|---|---|
| StarKey | Int64 | Unique star key. |
| StarName | String | Host-star name. |
| StarTempK | Double | Stellar surface temperature in kelvin; Sun 5,772 K. |
| StarTempKUpper / Lower | Double | Positive upper / negative lower stellar-temperature offsets. |
| StarRadiusSun | Double | Stellar radius in solar radii; Sun 1. |
| StarMassSun | Double | Stellar mass in solar masses; Sun 1. |
| StarLogLuminosity | Double | log10 luminosity relative to Sun; Sun 0. |
| StarMetallicity | Double | Heavy-element share relative to Sun on log scale; Sun 0. |
| StarAgeGyr | Double | Stellar age in Gyr; Sun 4.6. |
| SpectralTypeRaw | String | Published spectral type text, e.g. G2 V. |
| DistancePc | Double | Distance in parsecs; 1 pc = 3.26 ly. |
| DistancePcUpper / Lower | Double | Positive upper / negative lower distance offsets. |
| VisualMagnitude | Double | Apparent visual magnitude; lower is brighter; naked-eye limit about 6. |
| RA | Double | Right ascension in degrees. |
| Dec | Double | Declination in degrees. |
| StarsInSystem | Int64 | Number of stars in system. |
| PlanetsInSystem | Int64 | Number of known planets in system. |
| SpectralClass | String | Spectral class O, B, A, F, G, K or M; Sun is G. |
| DistanceLy | Double | Distance from Earth in light-years. |
| HZInnerFlux | Double | Starlight at hot edge of star HZ relative to Earth. |
| HZOuterFlux | Double | Starlight at cold edge of star HZ relative to Earth. |
| HZInnerAU | Double | Hot HZ edge distance in AU. |
| HZOuterAU | Double | Cold HZ edge distance in AU. |
| HZModelRange | String | Zone-edge model applicability: Within, Extrapolated, Outside model range, No star temperature. |

## DimDiscovery

| Column | Type | Meaning |
|---|---|---|
| DiscoveryKey | Int64 | Unique discovery dimension key. |
| DiscoveryMethod | String | Detection method (e.g. Transit, Radial Velocity, Microlensing, Imaging). |
| Facility | String | Observatory or mission facility associated with discovery. |
| Telescope | String | Telescope used. |
| Mission | String | Mission grouping such as Kepler, K2, TESS, Other space or Ground-based. |

## DimYear

| Column | Type | Meaning |
|---|---|---|
| Year | Int64 | Discovery publication year. |
| Decade | String | Decade label, e.g. 2010s. |
| Era | String | Project grouping: Early ground surveys, Kepler era or TESS era. |

## RefSolarSystem

| Column | Type | Meaning / unit |
|---|---|---|
| PlanetName | String | Solar System planet. |
| OrbitalPeriodDays | Double | Orbit period in days. |
| OrbitDistanceAU | Double | Mean orbital distance in AU. |
| RadiusEarth | Double | Radius in Earth radii. |
| MassEarth | Double | Mass in Earth masses. |
| Eccentricity | Double | Orbital eccentricity. |
| EquilibriumTempK | Double | No-atmosphere equilibrium temperature, K. |
| Insolation | Double | Received starlight relative to Earth. |
| StarName | String | Always Sun in supplied reference. |
| StarTempK | Double | Solar surface temperature, K. |
| HZInnerFlux / HZOuterFlux | Double | Hot/cold Sun HZ flux edges relative to Earth. |
| HZStatus | String | Solar System planet HZ status. |
| HZPosition | Double | Relative position between HZ edges. |
| HZCertainty | String | HZ certainty; Solar System reference has no uncertainty. |
| SizeBasis | String | Basis used for size class. |
| SizeClass | String | Planet-size category. |
| RockyCertainty | String | Rocky-size certainty. |
| IsBaselineCandidate | Boolean | Whether baseline candidate definition is met. |
| CandidateConfidence | String | Confidence class, if applicable. |
| EarthSimilarity | Double | 0–1 comparison score; Earth 1. |

## Relationship and interpretation notes

Active many-to-one single-direction relationships: FactPlanet[StarKey] → DimStar[StarKey]; FactPlanet[DiscoveryKey] → DimDiscovery[DiscoveryKey]; FactPlanet[DiscoveryYear] → DimYear[Year]; and FactPlanet[SnapshotDate] → hidden local date table[Date]. RefSolarSystem is not related. Lower uncertainty columns contain signed negative offsets. A blank is missing, not zero; estimated values and upper/lower limits are explicit provenance categories. Never aggregate these physical columns by sum for scientific interpretation; use record-level distributions or suitable robust summaries.
