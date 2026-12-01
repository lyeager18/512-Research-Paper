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
- **region units.** 26 harmonized regions (indonesia 6, vietnam 6, malaysia 5, thailand 5, philippines 4). few clusters, so wild cluster bootstrap for inference. exposure varies only between large regions, so results are read as associations.
- **harmonization.** indonesia wave 4 western new guinea and maluku are merged to match wave 5 "maluku papua"; lesser sunda = bali nusa. malaysia "east malaysia" (w4) = "borneo malaysia" (w5). vietnam central highlands drops from 90 (w4) to 40 (w5) respondents, so treat it with caution. script: `code/01_region_inventory.ipynb`; output: `data/region_crosswalk.csv`.
- **unverified.** malaysia region-to-state assignment is assumed (tech reports do not list states). vietnam province lists and philippines edge provinces (palawan, mindoro, bicol) to confirm against the reports.
- **literature framing.** wellner et al. (2025) already cover asia within a 126-country gallup sample (philippines not in table b1), so the gap is southeast asia-specific estimates and economic-security outcomes, not "africa only".

## open questions (2026-12-01)
- which geogcdf projects have usable completion dates in the five countries?
- does exposure vary enough across 26 regions to identify effects?
