# research log

short entries to track research decisions and progress

## 2026-11-11
- **waves 3-5 only** wave 3 (about 2010-2012) is the pre-bri baseline; waves 4-5 are the post-period. wave 6 excluded: covid-19 overlap confounds the post-period and aiddata commitments end in 2021.
- **outcomes** h1: core topic a (economic evaluation), the only item present in all three waves. h2: china items (good/harm, influence) plus core topic m (trust in government). wave 3's "impressions of china" item may not be comparable with waves 4-5; to confirm in codebooks.
- **buffer** exclude respondents 25-50 km from a project to limit spillover. i hope this is possible.
- **model** staggered did 
- **respondent locations** built from abs technical-report sampling frames (province, district, commune). wave 3 and wave 4 vietnam reports show mostly different communes each wave, so treatment is defined at district or province level where samples overlap.
- **changes** laos has been dropped. not confirmed in the abs waves used.

## 2026-12-01
- **regional design approved by professor** the abs files carry only a broad `region` variable (no province or district identifiers). treatment is region-level exposure, not a 25 km buffer. main analysis uses waves 4-5.
- **changes** cambodia has no wave 5, dropped. 
- **countries** indonesia, malaysia, philippines, thailand, vietnam. 
- **wave 3** excluded from the main panel: regions are recoverable only for the philippines and thailand. may be used as a robustness check there.
- **region units** 26 regions (indonesia 6, vietnam 6, malaysia 5, thailand 5, philippines 4). few clusters, so wild cluster bootstrap for inference. exposure varies only between large regions, so results are read as associations.
- **harmonization** indonesia wave 4 western new guinea and maluku are merged to match wave 5 "maluku papua"; lesser sunda = bali nusa. malaysia "east malaysia" (w4) = "borneo malaysia" (w5). vietnam central highlands drops from 90 (w4) to 40 (w5) respondents, so treat it with caution. code to run: `code/01_region_inventory.ipynb`; output: `data/region_crosswalk.csv`.

## 2026-12-03
- **aidData loaded** downloaded `all_combined_global.gpkg.zip` from the geogcdf github release (v3.0) into `data/aiddata/` (gitignored). the file has one layer (9,404 projects worldwide) with project year, status, sector, amount and geometry.
- **project counts** 586 projects in the five countries: 468 completed, 82 in implementation, 36 pipeline. indonesia 181, philippines 134, vietnam 116, malaysia 101, thailand 54. thailand is thin for 5 regions. code to run: `code/03_aiddata_counts.ipynb`.
- **geopandas installed** for reading the geopackage and the spatial join.
- **next** projects have no region identifiers, so they need to be joined to region boundaries (geoboundaries adm1, 2017 release) and then grouped into the 26 regions using `adm1_members` in `data/region_crosswalk.csv`. downloaded indonesia and malaysia.

- **deadline change.** professor said results can be submitted after the dec 15 deadline. the dec 15 paper will have an expected results section (hypotheses, expected signs, reasoning, alternative explanations, what would change my mind) in place of results. he wants the paper to be analytical and argumentative. my target for the results is jan 13, 2027 (to confirm with the professor). still to confirm whether the conclusion is due on dec 15.

## to do (2026-12-04)
1. download geoboundaries adm1 geojson for philippines, thailand, vietnam into `data/boundaries/` and add that folder to `.gitignore`.
2. spatial join in `03_aiddata_counts.ipynb`: assign each project to an adm1 province.
3. fill `adm1_members` in `data/region_crosswalk.csv` (check malaysia states, vietnam provinces, philippines edge provinces first), then count projects per region.
4. clear outputs on `00_country_data.ipynb` and `03_aiddata_counts.ipynb` before committing.
5. draft the data section (abs waves 4-5, variables, aiddata) and email the professor about what the results section needs by dec 15.

## open questions (2026-12-01)
- which geogcdf projects have usable completion dates in the five countries?
- does exposure vary enough across 26 regions to identify effects?
