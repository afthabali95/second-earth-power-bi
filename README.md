# Find Us a Second Earth

A Power BI report that searches 6,470 known planets for the ones most like Earth, and shows how much to trust the answer.

**If you could point a telescope at only a few, start with TOI-700 d, then LP 890-9 c, then TRAPPIST-1 e.**

Built from the Round 2 brief of the Power BI Dataviz World Championships 2027.

![The Shortlist page: 18 planets ranked by worst-case similarity to Earth, with TOI-700 d first](images/the-shortlist.png)

## What I found

- **Very few planets qualify.** Of 6,470 known planets, 21 are both rocky in size and in their star's habitable zone. Three of those are flagged as controversial, which leaves 18 to rank.
- **TOI-700 d comes first**, with a similarity to Earth of 0.884 at worst and 0.955 at best, where Earth is 1.
- **That holds up when sizes are uncertain.** It stays first at all nine size-error settings tested.
- **It is not certain.** Its starlight could be just past the hot edge of its star's habitable zone. If strength of evidence counts before similarity, it drops to 13th and TRAPPIST-1 e comes first.

"Earth-like" here means similar in size and starlight. It does not mean habitable: the data says nothing about air, water or life.

## How the ranking works

Most planet measurements come with an error range. Ranking on the best estimate alone rewards planets we know little about, so this report ranks by the **worst case**: the lowest similarity to Earth that a planet's error ranges allow. A planet ranks high only if it still looks Earth-like when the errors go against it.

Seven of the 18 have only an estimated size, with no error range. For those, I assumed the true size could be 22% smaller or 39% larger, based on 360 small planets in the same data with both size and mass measured. Missing values stay missing and are never filled in.

The full method, formula and limits are in [METHODOLOGY.md](METHODOLOGY.md).

## The report

### A two-minute walkthrough

1. Start with [The Census](images/the-census.png) and follow the filters from 6,470 planets to 21 candidates.
2. Open [The Shortlist](images/the-shortlist.png). Three controversial candidates are excluded. Compare the lower and upper similarity scores for the remaining 18.
3. Select TOI-700 d in the [Candidate Dossier](images/candidate-dossier.png). Its starlight range explains why even the top-ranked planet could fall outside the habitable zone.
4. In [How Sure Are We?](images/how-sure-are-we.png), change the size assumption, then compare ranking methods. TOI-700 d stays first across the nine size settings but falls to 13th when evidence quality takes priority.

To inspect the calculation, compare the [ranking method](METHODOLOGY.md) with the [DAX measures](SecondEarth.SemanticModel/definition/tables/FactPlanet.tmdl).

### The Census
What has been found so far, how it was found, and how 6,470 planets narrow down to 18.

![The Census page: discoveries by year, planet size against starlight, and the steps from 6,470 planets to a shortlist of 18](images/the-census.png)

### Candidate Dossier
Pick any of the 21 candidates to see its measurements, errors, star, place in the habitable zone and warnings.

![The Candidate Dossier page showing TOI-700 d: its facts, its discovery and star, and its starlight range crossing the hot edge of the habitable zone](images/candidate-dossier.png)

### How Sure Are We?
Move a slider to change the size assumption, and compare the ranking with other methods.

![The How Sure Are We page: a size-error slider, a line chart of rank at each setting, and a table comparing ranking methods](images/how-sure-are-we.png)

## Open it yourself

1. Download [SecondEarth.pbix](SecondEarth.pbix).
2. Open it in [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), which is free and runs on Windows.

The data is already inside the file, so there is no need to refresh. Refreshing looks for the CSV files in `C:\Earth2\csv\` and fails if they are not there.

## How it was built and checked

- Four pages and 32 visuals, all built into Power BI, with 83 DAX measures.
- Rankings and planet details were checked against separate calculations from the CSV files.
- Every visual has alt text, and all four pages were tested by keyboard. They have not been tested with a screen reader.

## What is in this repo

| File or folder | What it is |
|---|---|
| [SecondEarth.pbix](SecondEarth.pbix) | The finished report |
| `SecondEarth.pbip`, `SecondEarth.Report`, `SecondEarth.SemanticModel` | The same report as a Power BI project, for reading the DAX and layout as text |
| `FactPlanet.csv`, `DimStar.csv`, `DimDiscovery.csv`, `DimYear.csv`, `RefSolarSystem.csv` | The supplied data |
| [METHODOLOGY.md](METHODOLOGY.md) | How planets are chosen and ranked |
| [CHANGELOG.md](CHANGELOG.md) | What was changed and checked |
| [DATA_DICTIONARY.md](DATA_DICTIONARY.md) | What each data field means |
| `Round 2 - Earth 2 starter 1.pbix` | The original competition starter file, unchanged |

## Data

The planet data was supplied with the competition. It comes from the NASA Exoplanet Archive and is frozen at 15 November 2026. No other data was added.
