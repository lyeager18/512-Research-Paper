# Regional Exposure to Chinese-Financed Belt and Road Infrastructure and Perceptions of Economic Security and Dependence in Southeast Asia

This is my research paper for my development economics class (master's in Applied Economics and Policy Analysis, University of Arizona). I'm keeping all of my work in this repo so the whole process is easy to follow, from the data to the final paper. The paper is due December 15, 2026.

## What I'm asking
Do people in regions with more Chinese-financed infrastructure feel more economically secure, or do they worry more about depending on China?

I have two hypotheses:
- **H1:** Regions with more visible transportation projects (high-speed rail, highways, ports) will report better views of the local economy and of China's economic role.
- **H2:** Regions with more resource-extraction or energy projects will report more worry about national sovereignty and economic vulnerability.

## Countries
Indonesia, Malaysia, the Philippines, Thailand, and Vietnam. I started with Cambodia too, but it wasn't surveyed in Wave 5, so I dropped it.

## How I'm answering it
I'm combining two kinds of data:
- **Survey answers** from the Asian Barometer Survey (Waves 4 and 5, roughly 2014 to 2021). It asks people about the economy, their trust in government, and their views of China.
- **Project locations** from AidData's database of Chinese-financed projects (GeoGCDF v3.0), which gives me where each project is, what type it is, and (where available) its dates.

My original plan was to measure how close each person lives to a project. That wasn't possible, because the survey files only say which large region a person lives in (for example, Mindanao or the Northeast), not their exact location. So I'm measuring how much Chinese-financed infrastructure each region has, and comparing regions and survey waves. That gives me 26 regions across the five countries. With so few regions, I can only describe associations. I can't claim that the projects cause the differences in opinion.

## Data
| Data | Source | What I use it for |
|---|---|---|
| Survey responses | Asian Barometer Survey, Waves 3 to 5 | Perceptions (the outcomes) |
| Chinese-financed projects | AidData GeoGCDF v3.0 | How much infrastructure each region has |
| Region boundaries | GADM / geoBoundaries | Matching projects to survey regions |
| Nighttime lights | VIIRS and DMSP-OLS | Controlling for local economic activity |

Wave 3 is only a backup, because I can only match regions for two countries in that wave. The survey data can't be shared, so it is not in this repo. Details on where each source comes from are in `data/README.md`.

## What's in this repo
```
proposal/   my research proposal
data/       notes on the data and the region crosswalk (the raw survey files stay on my computer)
code/       my scripts and notebooks, numbered in the order I run them
output/     tables and figures
notes/      a log of the choices I made and why
```

## Where I am
- [x] Proposal written, and my professor approved the regional design
- [x] Survey data downloaded for all five countries
- [x] Region names matched across Waves 4 and 5 (`code/01_region_inventory.ipynb`)
- [ ] Download the AidData projects and match them to regions
- [ ] Line up the survey questions across waves
- [ ] Run the analysis
- [ ] Write the paper

## Limits I already know about
- Projects aren't placed randomly, so regions with more projects may differ in other ways.
- With only 26 regions, my estimates won't be very precise.
- People may not know that a project is Chinese-financed.
- Answers about China may be shaped by what people feel safe saying, especially in some countries.

## Running my code
1. Request the Asian Barometer data and put each wave in `data/Wave 3`, `data/Wave 4`, and `data/Wave 5`.
2. Run the files in `code/` in number order. `00_country_data.ipynb` opens every dataset so you can look at it.
