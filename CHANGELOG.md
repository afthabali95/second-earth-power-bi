# Change Log

## Documentation

- Added a four-page walkthrough with direct links to report screenshots, ranking methodology and DAX measures.

## 2026-12-22

**Methodology**
- Worst-case similarity approved as the shortlist ranking. `METHODOLOGY.md` rewritten; the Pareto draft is in `_backup/METHODOLOGY.pareto-draft.md`.
- Corrected the claim that the EarthSimilarity formula is undocumented, in `METHODOLOGY.md` and `EDA_VALIDATION.md`. It is on the starter's Data Dictionary page.

**Semantic model**
- Added 83 measures to `FactPlanet` in six display folders (30 with the ranking, 4 with the Shortlist, 16 with the Census, 18 with How Sure Are We?, 15 with the Candidate Dossier). Nothing else in the file changed; the original is `_backup/FactPlanet.before-measures.tmdl`.
- Added a calculated helper table, `Size Error Setting` (0% to 200% in steps of 25%), for the size-error slider. It was calculated on its own, without refreshing the CSV sources.
- Added a calculated helper table, `Dossier Row`, holding only the row labels for the Candidate Dossier. Also calculated on its own, without a source refresh.
- The two assumed-radius-error measures are now multiplied by the slider. At the default of 100% they give the same results as before.
- Data, source partitions, Power Query and relationships unchanged. No refresh run.

**Validation**
- All 83 measures loaded without errors in Power BI Desktop and were run as DAX, directly or through a measure that uses them.
- For all 21 baseline candidates, ranges, worst case and best case match an independent CSV calculation, and all 18 ranks match.
- Slider ranks match an independent CSV calculation for all 18 planets at all nine settings, as do the published, best-case and evidence-first ranks.
- Candidate Dossier: 808 checks across all 21 candidates match the CSVs, covering values, errors, missing-value labels, chart ranges, ranks and zone warnings.
- Moving the slider does not change The Shortlist.
- Rank and headline unchanged when a discovery-method filter is applied.

**Report**
- Built The Shortlist on the existing page: headline, ranking chart with worst-to-best range, evidence table, Earth-like definition, missing-data note and unranked watchlist. Seven visuals, all built in.
- Added a dark theme, `SecondEarthDark.json`.
- Built The Census on the existing page: headline, discoveries by year and method, size against starlight, funnel to the shortlist, planet types and starlight gaps. Seven visuals, all built in.
- The size and starlight chart draws 5,789 planets. The other 681 lack a size or starlight value, or have starlight recorded as exactly 0, which log axes cannot show. No values were changed.
- The flat band near 13 Earth radii in that chart is mostly estimated sizes: 668 of the 733 planets in it with starlight under 100 times Earth's.
- Built a third page, How Sure Are We?: size-error slider, rank against size error, rank under five methods, and notes on the assumption, estimated values and limits. Eight visuals, all built in.
- The Pareto draft is not shown on that page, because it needs repeated passes that DAX cannot do simply. Its results stay in `RANKING_COMPARISON.md`.
- Built a fourth page, Candidate Dossier: pick any of the 21 candidates to see its facts with errors, its star and discovery, its place in the habitable zone, how it compares with Earth, its rank under four methods, and warnings. Ten visuals, all built in.
- Tried drillthrough to the Dossier and left it out. It clashed with the planet picker and left the page blank.
- The report opens on The Census.
- Originals: `_backup/report.before-shortlist.json` and `_backup/shortlist-page.before.json`.
- Removed the starter's four hidden pages (Read Me, Judging Criteria, Data Overview, Data Dictionary) and the three images only they used. They remain in the starter file.
- Fixed the tab order on all three pages. Power BI visits the highest tab-order number first, so the pages were being read from bottom to top.
- The Shortlist headline's alt text now reads out the three planets it names.
- Checked by eye in Power BI Desktop. Tab order tested by keyboard on all four pages. The slider and the planet picker can be set by keyboard. Not tested with a screen reader.

**Export**
- Saved the finished report as `SecondEarth.pbix`: four pages, 32 built-in visuals, data included, slider at 100%, Dossier on TOI-700 d.

**Repository**
- Added `README.md` and an image of each report page in `images/`, exported from `SecondEarth.pbix`.
