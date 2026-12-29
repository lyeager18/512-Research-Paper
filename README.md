# Regional Exposure to Chinese-Financed Development Projects and Public Perceptions in Southeast Asia

This is my research paper for my development economics class (master's in Applied Economics and Policy Analysis, University of Arizona). I'm keeping all of my work in this repo so the whole process is easy to follow, from the data to the final paper. The draft was written in December 2026, and I'm aiming to complete the results by mid-January 2027.

## What I'm asking
Do people in regions with more Chinese-financed projects feel more or less economically secure, and how do they view China's influence?

I expect people in more exposed regions to view China's influence somewhat less favorably. If visibility drives perceptions, transport projects should show stronger associations than other types of projects.

## Countries
Indonesia, Malaysia, the Philippines, Thailand, and Vietnam. I started with Cambodia too, but it wasn't surveyed in Wave 5, so I dropped it.

## How I'm answering it
I'm combining two kinds of data:
- **Survey answers** from the Asian Barometer Survey (Waves 4 and 5, interviews from 2014 to 2019). It asks people about the economy, their trust in government, and their views of China.
- **Project locations** from AidData's database of Chinese-financed projects (GeoGCDF v3.0), which gives me where each project is, what type it is, and when it was committed.

My original plan was to measure how close each person lives to a project. That wasn't possible, because the survey files only say which large region a person lives in (for example, Mindanao or the Northeast), not their exact location.

Instead, exposure is the **cumulative number of projects committed in a region up to the survey year**. I compare how much exposure regions gained between the two waves with other regions in the same country (region and country-by-wave fixed effects), and use a wild cluster bootstrap because there are only 26 regions. I can only describe associations. I can't claim that the projects cause the differences in opinion.

A project is assigned to a region if at least 90% of its mapped length or area falls there. Projects just offshore go to the nearest region, and projects spanning several regions are excluded (27 of 586).

## Data
| Data | Source | What I use it for |
|---|---|---|
| Survey responses | Asian Barometer Survey, Waves 4 and 5 (Wave 3 for a placebo test) | Perceptions (the outcomes) and individual controls |
| Chinese-financed projects | AidData GeoGCDF v3.0 | Exposure in each region |
| Region boundaries | geoBoundaries (GADM for Vietnam) | Matching projects to survey regions |

Wave 3 regions can only be matched for the Philippines and Thailand. The survey data can't be shared, so it is not in this repo. Details on where each source comes from are in `data/README.md`.

## What's in this repo
```
proposal/   my research proposal
data/       notes on the data and the region crosswalk (raw files stay on my computer)
code/       notebooks, numbered in the order I run them
output/     tables and figures
notes/      a log of the choices I made and why
```

## Where I am
- [x] Proposal written, and my professor approved the regional design
- [x] Survey data downloaded and cleaned for Waves 4 and 5
- [x] AidData projects matched to the 26 survey regions
- [x] Exposure measure built and merged with the survey
- [x] First draft of the paper (without results)
- [ ] Run the main model and robustness checks
- [ ] Write the results

## Limits I already know about
- Projects aren't placed randomly, so regions with more projects may differ in other ways.
- With only 26 regions, my estimates won't be very precise.
- There are few transport projects, so the comparison by project type is exploratory.
- A committed project may not be built or visible yet, and people may not know it is Chinese-financed.
- Answers about China may be shaped by what people feel safe saying, especially in some countries.

## Running my code
1. Request the Asian Barometer data and put each wave in `data/Wave 3`, `data/Wave 4`, and `data/Wave 5`.
2. Download the AidData GeoGCDF v3.0 GeoPackage into `data/aiddata/` and the province boundary files into `data/boundaries/`.
3. Run the notebooks in `code/` in number order (they use `pandas`, `geopandas`, and `pyreadstat`):

| Notebook | What it does |
|---|---|
| `00_country_data` | Opens each survey dataset |
| `01_region_inventory` | Matches region names across waves |
| `02_clean_waves` | Cleans and stacks the survey |
| `03_aiddata_counts` | Loads the projects and places them in provinces |
| `04_province_to_region` | Assigns projects to survey regions |
| `05_exposure` | Counts projects by region and survey year |
| `06_analysis_file` | Merges exposure onto the survey |
