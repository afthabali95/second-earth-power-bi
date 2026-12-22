# Evidence-Aware Planet Selection (EAPS)

**Status:** Proposed project-specific decision framework for Selection Board review; not an established scientific index. This draft uses the supplied 2026-11-15 dataset and read-only outputs from the connected SecondEarth Power BI model. No source, model, or report changes were made.

## Purpose and interpretation

EAPS prioritizes which already-identified candidates merit follow-up investigation. It does not estimate habitability, support a claim about life, replace specialist review, or predict telescope feasibility. “Priority” means the order in which the supplied catalogue evidence is reviewed under the stated rules.

## Stage 1 — Eligibility

The existing model description defines `IsBaselineCandidate` as: the host star has habitable-zone (HZ) edges, the planet’s best-estimate irradiation is “In zone,” and the model classifies it as “Rocky.” A live read-only DAX check returned 6,470 exoplanets, 188 best-estimate HZ planets, 21 baseline candidates, 3 controversial baseline candidates, and 18 non-controversial baseline candidates. The definition and expected counts are therefore validated against the connected model.

**Primary set:** the 18 non-controversial baseline candidates. **Watchlist:** the three controversial baseline candidates are retained separately, unranked for the primary list. This does not claim that controversy disproves the planet; it limits the primary set to objects not flagged by the supplied `IsControversial` field. The watchlist includes GJ 667 C f, Kepler-186 f, and GJ 667 C e. Their EarthSimilarity-only positions among all 21 are 13, 18, and 19, respectively. No substitutes are introduced because eligibility is defined by the supplied baseline flag.

## Stage 2 — Earth similarity

The dictionary describes `EarthSimilarity` as a 0–1 score blending size and starlight, with Earth = 1 and blank if either input is missing. Its formula and component weights are not documented. EAPS uses the supplied value directly; it does not reweight radius or insolation a second time. Scores are used at their full precision returned by DAX (the stored values are represented to three decimal places in this extract). Ties resolve by ascending integer PlanetKey.

Similarity is not habitability. The score does not encode atmosphere, surface conditions, liquid water, biosignatures, or life detection; none of those conclusions can be drawn from this ranking.

## Stage 3 — Scientific evidence without double counting

Present these evidence groups beside each candidate and do not collapse them into one unexplained confidence number:

1. **HZ placement robustness:** `HZCertainty` describes whether the full starlight uncertainty range is inside the HZ. “Entirely in zone” is stronger modeled placement evidence than “Partly in zone.”
2. **Size robustness:** `RockyCertainty` describes whether the radius uncertainty range remains within 0.5–1.6 Earth radii. “Entirely rocky size” is stronger than “Partly rocky size.”
3. **Measurement provenance:** retain `RadiusSource`, `MassSource`, `MassType`, and `InsolationSource` as distinct categorical values. “Estimated,” “Upper limit,” and `Msini` are not interchangeable with a direct measured radius, irradiation, or true mass. In particular, `Msini` is a minimum-mass type. A mass upper limit is not a measured mass value.
4. **Uncertainty availability:** the supplied upper offsets are positive-direction allowances and lower offsets are signed negative. A missing offset pair means uncertainty is unavailable, not zero. The candidate-level validation found paired radius, mass, and insolation offsets for 12, 12, and 21 of 21 candidates; none had exactly one offset. Use these as provenance/interval information, not as independent replications of HZCertainty or RockyCertainty.
5. **HZ model domain:** `HZModelRange` identifies model-range status (18 Within and 3 Extrapolated in the baseline candidates). Extrapolated values merit a visible caveat; HZModelRange overlaps conceptually with modeled HZ placement and is not added as another weighted score in the primary EAPS ranking.
6. **Existing CandidateConfidence:** report the supplied High/Medium/Low label (3/9/9 among the 21), but do not use it as an additional ranking input. Its thresholds/formula are undocumented and likely summarize evidence already represented by source, uncertainty, and certainty fields. Treat it as a separate model classification, not a probability.

The 21 candidates have no missing central radius, mass, insolation, or EarthSimilarity in the supplied profile. They include estimated and limited measurements. Two lack equilibrium temperature, five lack eccentricity, six lack stellar age; distance, star temperature, and visual magnitude are present for all 21. Missing ancillary values remain blank and are not imputed. Missing uncertainty offsets are not assigned zero error.

## Stage 4 — Observational context

Distance, host spectral class, discovery method, stellar temperature and its offsets, apparent visual magnitude, and stellar age are shown as context. The candidate set has 12 Transit and 9 Radial Velocity discoveries, M/K host classes, and a wide distance range. Six stellar ages are missing. These factors can affect follow-up priorities but are not incorporated into ranking because no telescope, target visibility, brightness threshold, exposure-time, angular separation, or instrument specifications are supplied. Therefore EAPS makes no feasibility or observability claim. A Selection Board can use the context columns to form a later instrument-specific queue.

## Three ranking methods

All three methods use the same Stage 1 primary set of 18, keep the same three objects on the watchlist, preserve unrounded stored EarthSimilarity, and break exact score ties by PlanetKey ascending.

### Method A — Similarity-only order; evidence displayed separately

Sort the 18 primary candidates by EarthSimilarity descending, then PlanetKey ascending. No evidence field changes the rank. This is the least assumption-heavy comparator and makes clear that a high score can have weak or incomplete evidence. It is not a claim that similarity alone is a sufficient observing decision.

### Method B — Evidence-tier order, then similarity

Use a transparent lexicographic tier before EarthSimilarity:

- **Tier 1:** HZCertainty = Entirely in zone; RockyCertainty = Entirely rocky size; radius, mass, and insolation sources all Measured; MassType = Mass (not Msini); and both upper and lower offsets present for radius, mass, and insolation.
- **Tier 2:** both certainty fields Entirely, but the complete direct-measurement condition above is not met. This includes estimated radii or masses, mass limits, minimum masses, and/or missing offset pairs.
- **Tier 3:** at least one certainty field is Partly, regardless of otherwise favorable source fields.

Order Tier 1 before Tier 2 before Tier 3, then sort by EarthSimilarity descending and PlanetKey ascending within each tier. These tiers are explicit project rules, not model confidence categories or scientifically calibrated probabilities. They prioritize robust evidence before similarity and can cause large score tradeoffs.

### Method C — Pareto layers (recommended primary)

Compare each primary candidate on three ordered objectives: (a) maximize EarthSimilarity; (b) prefer a joint robustness flag of 1 only when both HZCertainty and RockyCertainty are Entirely (otherwise 0); and (c) prefer a complete direct evidence triad (all three sources Measured, MassType = Mass, and paired offsets for radius/mass/insolation) to other measurement evidence. The two certainty fields are combined into one robustness objective so they do not cast two separate votes. No criterion receives a numerical weight. Missing or indirect source categories are not converted into invented probabilities.

Candidate X dominates Y only if X is at least as good on every objective and strictly better on at least one. The first Pareto layer contains non-dominated candidates; remove them and repeat to create subsequent layers. Within each layer, order by EarthSimilarity descending then PlanetKey ascending to produce a deterministic full list. This preserves tradeoffs: a higher score cannot compensate for worse evidence inside the dominance comparison, while evidence does not erase the supplied score.

The direct-evidence triad is one composite objective so its source tags, mass type, and offset presence do not cast separate correlated votes. EarthSimilarity and the joint robustness flag are related because the score blends size and starlight while the certainty labels describe uncertainty around those physical dimensions; they answer different questions (central-value similarity versus robustness across the supplied ranges), so EAPS compares them without adding them into a composite score. HZModelRange and CandidateConfidence remain visible but are excluded from the core Pareto objectives to reduce overlap with HZ certainty and evidence already represented.

## Recommendation

Use **Method C** as the proposed primary Selection Board queue, with Pareto layer and within-layer score order shown together. It avoids arbitrary confidence weights, preserves the supplied similarity score, and makes evidence/suitability tradeoffs visible. Display the full evidence and context columns and keep the watchlist separate. Method A should remain available as the transparent score-only comparator. Method B is useful as a deliberately conservative sensitivity case, not as the sole answer, because its tier precedence can push high-similarity, partly uncertain candidates far down the queue.

A top-N cut is a Board decision, not an EAPS scientific threshold. If a working review packet needs a manageable set, top 5 and top 10 under Method C are shown in the comparison file, but no candidate is declared habitable or feasible.

## Limitations and approval items

- EarthSimilarity’s formula/weights and CandidateConfidence’s thresholds are undocumented.
- Model certainty categories are model outputs; their calibration and astrophysical model assumptions are not independently validated here.
- Evidence-tier definitions are project choices. Different treatment of MassType, source provenance, uncertainty completeness, or HZ model-range status changes priorities.
- The 21-record candidate set is small and preselected; ranks do not quantify detection completeness or occurrence rates.
- Distance, brightness, spectral class, and discovery method are not telescope-feasibility measures. Instrument, observing-window, sensitivity, and scheduling constraints are absent.
- Missing ancillary values and uncertainty offsets remain unknown; they are not zero or “low uncertainty.”

**Approval requested:** approve, revise, or reject the EAPS eligibility, the controversial watchlist policy, and Method C’s Pareto objectives/tie-break before any report or semantic-model changes.
