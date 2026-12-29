# Data documentation

Raw and cleaned data are **not committed** (see `.gitignore`). This file records where each source comes from.

| Source | Where to get it | Access | Downloaded | Version | Local folder |
|---|---|---|---|---|---|
| Asian Barometer Survey, Waves 3-5 | asianbarometer.org (online data application form) | Application required; redistribution restricted | 2026-11-11 | Waves 3, 4, 5 | `data/Wave 3`, `data/Wave 4`, `data/Wave 5` |
| ABS country technical reports | asianbarometer.org | Public | 2026-11-11 | Waves 3-5 | with each wave |
| AidData GeoGCDF (geospatial) | aiddata.org (GitHub repository linked from the data page) | Public | 2026-12-03 | 3.0 | `data/aiddata/` |
| geoBoundaries, ADM1 (Indonesia, Malaysia, Philippines, Thailand) | geoboundaries.org | Public | 2026-12-04 | | `data/boundaries/` |
| GADM, level 1 (Vietnam) | gadm.org | Public | 2026-12-04 | 4.1 | `data/boundaries/` |

Vietnam uses GADM because the geoBoundaries file reflects the 2025 province mergers, which postdate the survey waves.

## Files in this folder
- `region_crosswalk.csv` (committed): matches region names across survey waves and lists the provinces in each region.
- `clean/` (not committed): files created by the notebooks in `code/`.
