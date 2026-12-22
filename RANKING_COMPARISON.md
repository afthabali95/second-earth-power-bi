# EAPS Ranking Comparison

**Status:** Draft results for Selection Board methodology approval. Read-only DAX outputs from SecondEarth, dataset snapshot 2026-11-15. All methods rank the same 18 non-controversial baseline candidates; three controversial baseline candidates are retained in a separate watchlist. No report/model/data changes were made.

## Stage 1 validation

A successful live DAX query returned 6,470 exoplanets, 188 with best-estimate HZStatus = In zone, 21 IsBaselineCandidate rows, 3 controversial and 18 non-controversial. This matches the expected baseline. The 18-object primary list and 3-object watchlist retain all 21 eligible baseline objects without substitutions.

## Method definitions

- **A:** EarthSimilarity descending, PlanetKey ascending tie-break; evidence is displayed separately.
- **B:** Tier 1 (both certainty fields Entirely; measured radius/mass/insolation; MassType = Mass; paired offsets on all three), then Tier 2 (both certainty fields Entirely but not Tier 1), then Tier 3 (either certainty field Partly); score descending and key ascending within tier.
- **C:** Pareto layers using EarthSimilarity, one joint robustness flag (both certainty fields Entirely), and one composite direct-measurement-evidence flag. Non-dominated fronts are peeled iteratively; within each front score desc/key asc. See METHODOLOGY.md for full conditions and caveats.

EarthSimilarity is used as returned by DAX at full stored precision (three decimals in this data). The same score ties resolve with PlanetKey ascending. None of the rankings treats CandidateConfidence as a probability or telescope feasibility as known.

## Complete Method A ranking

| Rank | PlanetKey | Candidate | EarthSimilarity |
|---:|---:|---|---:|
| 1 | 2308 | TOI-700 d | 0.925 |
| 2 | 1923 | GJ 3378 b | 0.897 |
| 3 | 3832 | Kepler-1649 c | 0.897 |
| 4 | 6466 | LP 890-9 c | 0.885 |
| 5 | 1238 | GJ 1002 b | 0.86 |
| 6 | 2452 | Wolf 1069 b | 0.849 |
| 7 | 1635 | TRAPPIST-1 e | 0.845 |
| 8 | 5561 | Proxima Cen b | 0.845 |
| 9 | 6440 | Kepler-442 b | 0.822 |
| 10 | 3464 | Kepler-1652 b | 0.821 |
| 11 | 5125 | GJ 1061 d | 0.816 |
| 12 | 5674 | TOI-715 b | 0.793 |
| 13 | 6067 | Kepler-1229 b | 0.75 |
| 14 | 6155 | Kepler-62 f | 0.735 |
| 15 | 6241 | TRAPPIST-1 f | 0.677 |
| 16 | 4732 | Teegarden's Star c | 0.659 |
| 17 | 1593 | GJ 1002 c | 0.581 |
| 18 | 1354 | TRAPPIST-1 g | 0.575 |

## Complete Method B ranking

| Rank | Tier | PlanetKey | Candidate | EarthSimilarity |
|---:|---:|---:|---|---:|
| 1 | 1 | 1635 | TRAPPIST-1 e | 0.845 |
| 2 | 1 | 6241 | TRAPPIST-1 f | 0.677 |
| 3 | 1 | 1354 | TRAPPIST-1 g | 0.575 |
| 4 | 2 | 3832 | Kepler-1649 c | 0.897 |
| 5 | 2 | 1238 | GJ 1002 b | 0.86 |
| 6 | 2 | 2452 | Wolf 1069 b | 0.849 |
| 7 | 2 | 5561 | Proxima Cen b | 0.845 |
| 8 | 2 | 5125 | GJ 1061 d | 0.816 |
| 9 | 2 | 6067 | Kepler-1229 b | 0.75 |
| 10 | 2 | 6155 | Kepler-62 f | 0.735 |
| 11 | 2 | 4732 | Teegarden's Star c | 0.659 |
| 12 | 2 | 1593 | GJ 1002 c | 0.581 |
| 13 | 3 | 2308 | TOI-700 d | 0.925 |
| 14 | 3 | 1923 | GJ 3378 b | 0.897 |
| 15 | 3 | 6466 | LP 890-9 c | 0.885 |
| 16 | 3 | 6440 | Kepler-442 b | 0.822 |
| 17 | 3 | 3464 | Kepler-1652 b | 0.821 |
| 18 | 3 | 5674 | TOI-715 b | 0.793 |

## Complete Method C ranking

| Rank | Pareto layer | PlanetKey | Candidate | EarthSimilarity |
|---:|---:|---:|---|---:|
| 1 | 1 | 2308 | TOI-700 d | 0.925 |
| 2 | 1 | 3832 | Kepler-1649 c | 0.897 |
| 3 | 1 | 1635 | TRAPPIST-1 e | 0.845 |
| 4 | 2 | 1923 | GJ 3378 b | 0.897 |
| 5 | 2 | 1238 | GJ 1002 b | 0.86 |
| 6 | 2 | 6241 | TRAPPIST-1 f | 0.677 |
| 7 | 3 | 6466 | LP 890-9 c | 0.885 |
| 8 | 3 | 2452 | Wolf 1069 b | 0.849 |
| 9 | 3 | 1354 | TRAPPIST-1 g | 0.575 |
| 10 | 4 | 5561 | Proxima Cen b | 0.845 |
| 11 | 5 | 6440 | Kepler-442 b | 0.822 |
| 12 | 5 | 5125 | GJ 1061 d | 0.816 |
| 13 | 6 | 3464 | Kepler-1652 b | 0.821 |
| 14 | 6 | 5674 | TOI-715 b | 0.793 |
| 15 | 6 | 6067 | Kepler-1229 b | 0.75 |
| 16 | 7 | 6155 | Kepler-62 f | 0.735 |
| 17 | 8 | 4732 | Teegarden's Star c | 0.659 |
| 18 | 9 | 1593 | GJ 1002 c | 0.581 |

## Top-set comparison

| Set size | Method A | Method B | Method C | Pairwise overlap A/B; A/C; B/C |
|---:|---|---|---|---|
| 3 | TOI-700 d; GJ 3378 b; Kepler-1649 c | TRAPPIST-1 e; TRAPPIST-1 f; TRAPPIST-1 g | TOI-700 d; Kepler-1649 c; TRAPPIST-1 e | 0/3; 2/3; 1/3 |
| 5 | TOI-700 d; GJ 3378 b; Kepler-1649 c; LP 890-9 c; GJ 1002 b | TRAPPIST-1 e; TRAPPIST-1 f; TRAPPIST-1 g; Kepler-1649 c; GJ 1002 b | TOI-700 d; Kepler-1649 c; TRAPPIST-1 e; GJ 3378 b; GJ 1002 b | 2/5; 4/5; 3/5 |
| 10 | TOI-700 d; GJ 3378 b; Kepler-1649 c; LP 890-9 c; GJ 1002 b; Wolf 1069 b; TRAPPIST-1 e; Proxima Cen b; Kepler-442 b; Kepler-1652 b | TRAPPIST-1 e; TRAPPIST-1 f; TRAPPIST-1 g; Kepler-1649 c; GJ 1002 b; Wolf 1069 b; Proxima Cen b; GJ 1061 d; Kepler-1229 b; Kepler-62 f | TOI-700 d; Kepler-1649 c; TRAPPIST-1 e; GJ 3378 b; GJ 1002 b; TRAPPIST-1 f; LP 890-9 c; Wolf 1069 b; TRAPPIST-1 g; Proxima Cen b | 5/10; 8/10; 7/10 |

Method A and B have no common candidate in the top 3; they share 2/5 and 5/10 in the top 5/10. A and C share 2/3, 4/5, and 8/10. B and C share 1/3, 3/5, and 7/10. The methods express meaningfully different priorities, especially at the very top.

## Candidate rank changes (primary 18)

Positive deltas mean the rank number moved down relative to Method A; negative deltas mean it moved up. The full row-level values are also in RANKING_COMPARISON.csv.

| Candidate | A rank | B rank | B − A | C rank | C − A |
|---|---:|---:|---:|---:|---:|
| TOI-700 d | 1 | 13 | +12 | 1 | 0 |
| GJ 3378 b | 2 | 14 | +12 | 4 | +2 |
| Kepler-1649 c | 3 | 4 | +1 | 2 | -1 |
| LP 890-9 c | 4 | 15 | +11 | 7 | +3 |
| GJ 1002 b | 5 | 5 | 0 | 5 | 0 |
| Wolf 1069 b | 6 | 6 | 0 | 8 | +2 |
| TRAPPIST-1 e | 7 | 1 | -6 | 3 | -4 |
| Proxima Cen b | 8 | 7 | -1 | 10 | +2 |
| Kepler-442 b | 9 | 16 | +7 | 11 | +2 |
| Kepler-1652 b | 10 | 17 | +7 | 13 | +3 |
| GJ 1061 d | 11 | 8 | -3 | 12 | +1 |
| TOI-715 b | 12 | 18 | +6 | 14 | +2 |
| Kepler-1229 b | 13 | 9 | -4 | 15 | +2 |
| Kepler-62 f | 14 | 10 | -4 | 16 | +2 |
| TRAPPIST-1 f | 15 | 2 | -13 | 6 | -9 |
| Teegarden's Star c | 16 | 11 | -5 | 17 | +1 |
| GJ 1002 c | 17 | 12 | -5 | 18 | +1 |
| TRAPPIST-1 g | 18 | 3 | -15 | 9 | -9 |

Across 18 primary candidates, B versus A has mean absolute rank shift 6.22, maximum 15, and 16 candidates move. C versus A has mean absolute shift 2.56, maximum 9, and 16 candidates move. Method B’s largest shift is TRAPPIST-1 g (rank 18 to 3); Method C’s largest shifts are TRAPPIST-1 f and g (15 to 6; 18 to 9).

## Controversial watchlist

These three retain their model scores and confidence labels but receive no primary A/B/C rank under the approved-proposal assumption. Their Method A positions if all 21 baseline candidates were score-sorted are shown for context only.

| PlanetKey | Candidate | EarthSimilarity | CandidateConfidence | All-21 score position |
|---:|---|---:|---|---:|
| 187 | GJ 667 C f | 0.764 | Low | 13 |
| 615 | Kepler-186 f | 0.615 | Medium | 18 |
| 5647 | GJ 667 C e | 0.599 | Low | 19 |

## Sensitivity

- **Tier precedence (Method B):** relative to score-only Method A, mean absolute rank change is 6.22 places, max 15; only 2/18 remain in the same position. Top-3 overlap is zero. This confirms Method B is highly sensitive to the policy choice to put certainty/evidence tiers ahead of similarity.
- **Pareto evidence objective:** removing the composite direct-evidence objective from C changes 16/18 ranks, mean absolute change 2.44 and max 9. The top five without that evidence objective are TOI-700 d, Kepler-1649 c, GJ 3378 b, GJ 1002 b, LP 890-9 c (4/5 overlap with C). The inclusion is consequential and should be explicitly approved.
- **HZModelRange:** adding Within-over-Extrapolated as an additional Pareto objective changes no final rank in this candidate set. It remains displayed as a caveat; it overlaps with HZ-certainty modeling, so the primary C method excludes it to avoid duplicate influence.
- **Controversy filter:** excluding the three flagged planets leaves 18 primary candidates and does not promote any non-baseline planet. The three controversial records remain available in the watchlist.
- **Tie behavior:** candidate scores include ties (0.897 and 0.845); ascending PlanetKey is applied after score wherever score resolves an ordering. Method B uses evidence tier first; Method C uses Pareto front first.

## Observational context and missingness

The 21 baseline candidates comprise 12 Transit and 9 Radial Velocity discoveries. All have a distance, stellar temperature, apparent visual magnitude, and M/K spectral class in the queried model output; 6 of 21 lack stellar age. Distance, brightness, and stellar properties are contextual only; with no telescope/instrument specifications, no observing feasibility is asserted. `HZModelRange` is Within for 18 and Extrapolated for 3. Central candidate radius, mass, insolation, and similarity are present in the supplied profile, while provenance still includes estimates, a mass upper limit, and `Msini` minimum-mass cases; missing mass/radius uncertainty offsets are left missing.

## Non-technical interpretation

- **A** asks: “Which baseline candidates score most Earth-like according to the existing model?” It puts TOI-700 d first, but does not let uncertainty alter the order.
- **B** asks: “Which candidates have the strongest combined certainty and direct measurement record first?” It puts TRAPPIST-1 e/f/g first despite lower model similarity scores. That is a deliberate evidence-first tradeoff, not a claim that those planets are more habitable.
- **C** asks: “Which candidates are not clearly worse than another across similarity, joint HZ/rocky robustness, and direct measurement evidence?” It keeps non-dominated tradeoffs near the top and uses similarity only to order candidates within each tradeoff layer. Its top three are TOI-700 d, Kepler-1649 c, and TRAPPIST-1 e.

## Proposed primary recommendation

Recommend **Method C (Pareto layers)** for Board review because it makes tradeoffs explicit without inventing numerical confidence weights or reweighting size/insolation. Keep Method A alongside it as a score-only reference and Method B as a conservative sensitivity scenario. The Board should approve the direct-evidence composite and the 18+3 eligibility/watchlist policy before report implementation.
