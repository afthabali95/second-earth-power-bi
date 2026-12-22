# Power BI Championship Project Instructions

## Data and model safeguards

1. Use only the supplied dataset frozen on November 15, 2026.
2. Never change original dataset values, source partitions, Power Query transformations, or existing relationships without explicit user approval.
3. Do not refresh the original CSV sources or import external data.
4. Calculated measures, calculated columns, helper tables, calculation groups, and parameters are permitted, subject to rule 15.
5. Never invent data, statistical results, or scientific conclusions.
6. Distinguish missing measurements, estimated measurements, upper/lower limits, and measurement uncertainty in analysis and presentation.
7. Preserve the original starter file and maintain a change log for project changes.

## Report structure and visuals

8. The mandatory report pages are **The Census** and **The Shortlist**. Populate existing pages rather than duplicating them.
9. Use no more than five competition pages, each 1920 × 1080 pixels. Hidden tooltip pages are exempt.
10. Use native Power BI visuals by default; at least 75% of visuals must be built in.
11. Do not use planet photographs or artistic impressions.
12. Accessibility is mandatory: provide alt text, readable labels, sufficient contrast, keyboard navigation, and a meaningful tab order.

## Shortlist and validation

13. The shortlist must contain 5–25 ranked candidates and state its Earth-likeness criteria, measurement uncertainty treatment, and missing-data treatment clearly.
14. Validate all DAX measures using actual DAX queries; do not claim validation unless query execution and results have been observed.
15. Do not modify the semantic model or report until the analysis methodology is approved by the user. This does not prevent read-only inspection or methodology drafting.

## Current inspection context and tool limits

- The available local starter inspected for this request is `C:\Users\Ali\Downloads\earth2_csv\Round 2 - Earth 2 starter 1.pbix`. Its embedded model definition references five CSV files through `CsvFolder = "C:\Earth2\csv\"` and defines `FactPlanet`, `DimStar`, `DimDiscovery`, `DimYear`, and `RefSolarSystem`.
- The PBIX report definition has six pages: visible `The Census` and `The Shortlist`, plus hidden `Read Me`, `Judging Criteria`, `Data Overview`, and `Data Dictionary`. All are 1920 × 1080.
- At this inspection, the project folder did not contain a PBIP project. No Power BI semantic-model connection or DAX-query execution tool was exposed. Therefore, live connected-model state, actual DAX query validation, and PBIP-specific files cannot be inspected or validated from this session. Treat the embedded PBIX definition as the inspected artifact; do not imply otherwise.
- The report data dictionary and model comments define fields and units. When documenting or visualizing values, use those definitions and the supplied data only.
