# Change Log

## 2026-12-22

**Methodology**
- Worst-case similarity approved as the shortlist ranking. `METHODOLOGY.md` rewritten; the Pareto draft is in `_backup/METHODOLOGY.pareto-draft.md`.
- Corrected the claim that the EarthSimilarity formula is undocumented, in `METHODOLOGY.md` and `EDA_VALIDATION.md`. It is on the starter's Data Dictionary page.

**Semantic model**
- Added 50 measures to `FactPlanet` in five display folders (30 with the ranking, 4 with the Shortlist page, 16 with the Census page). Nothing else in the file changed; the original is `_backup/FactPlanet.before-measures.tmdl`.
- Data, source partitions, Power Query and relationships unchanged. No refresh run.

**Validation**
- All 50 measures loaded without errors in Power BI Desktop and were run as DAX, directly or through a measure that uses them.
- For all 21 baseline candidates, ranges, worst case and best case match an independent CSV calculation, and all 18 ranks match.
- Rank and headline unchanged when a discovery-method filter is applied.

**Report**
- Built The Shortlist on the existing page: headline, ranking chart with worst-to-best range, evidence table, Earth-like definition, missing-data note and unranked watchlist. Seven visuals, all built in.
- Added a dark theme, `SecondEarthDark.json`. It also changes the starter's hidden pages.
- Built The Census on the existing page: headline, discoveries by year and method, size against starlight, funnel to the shortlist, planet types and starlight gaps. Seven visuals, all built in.
- The size and starlight chart draws 5,789 planets. The other 681 lack a size or starlight value, or have starlight recorded as exactly 0, which log axes cannot show. No values were changed.
- The flat band near 13 Earth radii in that chart is mostly estimated sizes: 668 of the 733 planets in it with starlight under 100 times Earth's.
- The report opens on The Census.
- Originals: `_backup/report.before-shortlist.json` and `_backup/shortlist-page.before.json`.
- Checked by eye in Power BI Desktop. Tab order and alt text are set, but not yet tested with a keyboard or screen reader.
