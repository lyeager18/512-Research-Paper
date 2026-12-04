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

- **deadline change** professor said results can be submitted after the dec 15 deadline. the dec 15 paper will have an expected results section (hypotheses, expected signs, reasoning, alternative explanations, what would change my mind) in place of results. he wants the paper to be analytical and argumentative. my target for the results is jan 13, 2027 (to confirm with the professor). still to confirm whether the conclusion is due on dec 15.

## 2026-12-04
- **boundaries** geoboundaries adm1 geojson for indonesia (34 provinces), malaysia (16 states), thailand (77 provinces) and the philippines (17 regions, not provinces) in `data/boundaries/` (gitignored). the philippines file is about 500 MB and needs `OGR_GEOJSON_MAX_OBJ_SIZE = 0` to load.
- **vietnam boundaries** the geoboundaries vietnam file is the 2025 map, used gadm level 1 for vietname instead source:(`gadm41_vnm_1.json`, 63 provinces). that data has to remain git.ignored
- **province join** each project is assigned to one province using one point per project (the middle of the line or polygon) for each country. 539 of 586 projects are in a province. 47 do not (indonesia 22, philippines 15, thailand 5, vietnam 3, malaysia 2)code to run: `code/03_aiddata_counts.ipynb`.
- **uh oh: small sample** the real limit is 26 regions (about 52 region-waves), not 586 projects. exposure varies only between regions, so the effective sample is closer to 26 than to 12,734 respondents. the average is about 22 projects per region, but it is skewed (metro manila high, many regions low or zero), and thailand has only 54 projects over 5 regions. will try to account for this using a wild cluster bootstrap??
- **exposure measure (to decide)** after grouping provinces into regions, look at how projects spread across the 26. if many regions have zero or one project, use a yes/no or high/low exposure; if spread out, use counts and dollars (`amount_usd2021`). also try cumulative exposure before each survey year. wave 3 (philippines and thailand) stays a robustness check.
- **paper** write the small number of regions as a limitation and as the reason results are read as associations. it also goes into the rival explanations and "what would change my mind" parts of expected results.

## to do (next)
1. group provinces into the 26 survey regions (`adm1_members` in `data/region_crosswalk.csv`): vietnam first (63 provinces, 6 regions), then indonesia, malaysia, thailand, philippines. count projects per region.
2. decide the exposure measure (see above) and what to do with the 47 projects without a province.
3. clear outputs on `00_country_data.ipynb` and `03_aiddata_counts.ipynb` before committing.
4. draft the data section (abs waves 4-5, variables, aiddata) and email the professor about the results due date (target jan 13) and whether the conclusion is due on dec 15.

## open questions (2026-12-01)
- which geogcdf projects have usable completion dates in the five countries?
- does exposure vary enough across 26 regions to identify effects?
