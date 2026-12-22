# Shortlist Methodology: Worst-Case Similarity

**Status:** Approved by the project owner on 2026-12-22. Replaces the Pareto-layer draft, kept in `_backup/METHODOLOGY.pareto-draft.md`. "Method C" in `RANKING_COMPARISON.md` refers to that draft.

**Data:** supplied files only, frozen 2026-11-15.

## What "Earth-like" means here

A planet is on the shortlist when its best estimates say it is:

1. **Rocky size:** 0.5 to 1.6 Earth radii.
2. **In the habitable zone:** starlight between the zone edges for its star.
3. **Not flagged controversial** in the supplied data.

Rules 1 and 2 are the supplied `IsBaselineCandidate` flag and select 21 of 6,470 planets. Rule 3 leaves **18 ranked candidates**. The other three (GJ 667 C e, GJ 667 C f, Kepler-186 f) appear on an unranked watchlist.

This does not mean habitable. The data says nothing about atmosphere, water or life.

## How candidates are ranked

Candidates are ordered by **worst-case similarity**: the lowest Earth Similarity their size and starlight ranges allow. A planet ranks highly only if it still looks Earth-like when the errors go against it.

The score is the formula on the starter file's Data Dictionary page (R = radius, S = starlight, Earth = 1):

    EarthSimilarity = 1 - sqrt( 1/2 * [ ((R-1)/(R+1))^2 + ((S-1)/(S+1))^2 ] )

It reproduces all 5,835 supplied scores to three decimals. The worst case uses whichever end of each range is further from Earth. The best case uses the point in each range closest to Earth.

Ties go to the higher supplied score, then the lower `PlanetKey`. Slicers do not change the rank.

## Uncertainty

| Situation | Treatment |
|---|---|
| Error range supplied | Used as given |
| Radius estimated, no error range (7 of 18 ranked) | **Assumed** -22% / +39%, labelled as an assumption |
| Starlight error recorded as exactly 0 (Kepler-62 f) | Value used, but flagged "not credible". Its worst case is probably too favourable |
| Mass is a minimum, limit or estimate | Labelled. Mass does not affect the rank |
| Habitable-zone model extrapolated (TRAPPIST-1 e, f, g) | Show `HZModelRange` as a caveat. It does not affect the rank |

**Where -22% / +39% comes from:** 360 supplied planets of 0.5 to 8 Earth masses have both size and mass measured. Their measured radius was divided by the radius the dataset estimates at the same mass; the figures are the 16th and 84th percentiles. These are mostly transit discoveries, so they may not represent planets found by radial velocity.

**Sensitivity:** with errors of 0%, 10% or -22%/+39% on estimated radii, GJ 3378 b ranks 2nd, 3rd or 6th and TRAPPIST-1 e ranks 6th, 5th or 3rd. TOI-700 d is 1st every time.

The How Sure Are We? page scales the -22% / +39% assumption from 0% to 200%. TOI-700 d is 1st at all nine settings. Its rank does depend on the method: it is 2nd on best case and 13th if evidence quality is put ahead of similarity.

## Missing data

Missing values are never filled in or treated as zero. Planets with no radius or starlight value cannot be scored, which is not evidence against them. Across the catalogue, 50 planets lack a radius, 31 a mass and 596 a starlight value. All 21 baseline candidates have all three.

## Ranking

| Rank | Planet | Worst case | Supplied score | Best case | Rank on supplied score |
|---:|---|---:|---:|---:|---:|
| 1 | TOI-700 d | 0.884 | 0.925 | 0.955 | 1 |
| 2 | LP 890-9 c | 0.869 | 0.885 | 0.897 | 4 |
| 3 | TRAPPIST-1 e | 0.831 | 0.845 | 0.859 | 7 |
| 4 | GJ 1002 b | 0.797 | 0.860 | 0.880 | 5 |
| 5 | Wolf 1069 b | 0.784 | 0.849 | 0.866 | 6 |
| 6 | GJ 3378 b | 0.780 | 0.897 | 0.990 | 2 |
| 7 | Proxima Cen b | 0.774 | 0.845 | 0.878 | 8 |
| 8 | Kepler-1652 b | 0.760 | 0.821 | 0.877 | 10 |
| 9 | Kepler-62 f | 0.727 | 0.735 | 0.743 | 14 |
| 10 | Kepler-1649 c | 0.722 | 0.897 | 0.913 | 3 |
| 11 | GJ 1061 d | 0.712 | 0.816 | 0.875 | 11 |
| 12 | Kepler-1229 b | 0.710 | 0.750 | 0.793 | 13 |
| 13 | TOI-715 b | 0.696 | 0.793 | 0.845 | 12 |
| 14 | TRAPPIST-1 f | 0.666 | 0.677 | 0.688 | 15 |
| 15 | Teegarden's Star c | 0.623 | 0.659 | 0.675 | 16 |
| 16 | TRAPPIST-1 g | 0.566 | 0.575 | 0.585 | 18 |
| 17 | Kepler-442 b | 0.556 | 0.822 | 0.933 | 9 |
| 18 | GJ 1002 c | 0.544 | 0.581 | 0.595 | 17 |

## Limits

- The method favours well-measured planets. Kepler-442 b ranks 17th because its starlight range is wide, not because it is known to be unlike Earth.
- Supplied ranges are treated as reasonable bounds, not absolute limits.
- Similarity covers size and starlight only.
- No telescope details are supplied, so the ranking makes no claim about how easy a planet is to observe.
