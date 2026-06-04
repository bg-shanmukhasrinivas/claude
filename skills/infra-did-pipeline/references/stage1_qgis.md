# Stage 1 — QGIS Spatial Pipeline Reference

## Overview

Stage 1 splits across QGIS (intersection) and Stata (cleaning + deduplication + joining).

| Step | Tool | What happens |
|---|---|---|
| 1a | PyQGIS | Loop over buffer distances → intersect each buffer with the empty grid → export one CSV per distance |
| 1b | Stata | Clean each CSV (keep min-year per grid_id) → join all to the empty grid |

---

## Step 1a — PyQGIS intersection script

Save as: `qgis/01_intersect_buffers_<<PROJECT_NAME>>.py`

```python
import processing
import os
from qgis.core import QgsVectorLayer

# ── USER PARAMETERS ───────────────────────────────────────────────────────────
PROJECT_NAME   = "<<PROJECT_NAME>>"
BUFFER_PATH    = r"<<PROJECT_ROOT>>\data\raw\buffers"
OUTPUT_PATH    = r"<<PROJECT_ROOT>>\data\processed\intersections"
GRID_FILE      = r"<<PROJECT_ROOT>>\data\raw\Grid_DE_Empty.shp"

# Distance labels — must match buffer filenames exactly
DISTANCES      = ["0_5", "1", "2", "3", "4", "5", "6", "7", "8", "16"]
# ─────────────────────────────────────────────────────────────────────────────

os.makedirs(OUTPUT_PATH, exist_ok=True)

for d in DISTANCES:
    input_file  = os.path.join(BUFFER_PATH, f"Buff_{d}KM_{PROJECT_NAME}.shp")
    output_file = os.path.join(OUTPUT_PATH, f"Int_{d}KM_{PROJECT_NAME}.shp")

    layer = QgsVectorLayer(input_file, f"Buff_{d}KM", "ogr")
    if not layer.isValid():
        print(f"ERROR loading: {input_file}")
        continue

    processing.run("native:intersection", {
        'INPUT':                input_file,
        'OVERLAY':              GRID_FILE,
        'INPUT_FIELDS':         [],
        'OVERLAY_FIELDS':       [],
        'OVERLAY_FIELDS_PREFIX': '',
        'OUTPUT':               output_file
    })
    print(f"Created: Int_{d}KM_{PROJECT_NAME}.shp")


# ── Export to CSV ──────────────────────────────────────────────────────────────
for d in DISTANCES:
    shp_path = os.path.join(OUTPUT_PATH, f"Int_{d}KM_{PROJECT_NAME}.shp")
    csv_path = os.path.join(OUTPUT_PATH, f"Int_{d}KM_{PROJECT_NAME}.csv")

    layer = QgsVectorLayer(shp_path, f"Int_{d}KM", "ogr")
    if not layer.isValid():
        print(f"WARNING: Could not load {shp_path}")
        continue

    field_names = [field.name() for field in layer.fields()]
    with open(csv_path, "w", encoding="utf-8") as f:
        f.write(",".join(field_names) + "\n")
        for feature in layer.getFeatures():
            values = [str(feature[fn]) for fn in field_names]
            f.write(",".join(values) + "\n")

    print(f"Exported: {csv_path}")

print("Stage 1a complete.")
```

---

## Step 1b-i — Clean each intersection (Stata)

Save as: `stata/do/01a_clean_intersections_<<PROJECT_NAME>>.do`

```stata
clear all
set more off
cap log close
log using "stata/log/01a_clean_intersections_<<PROJECT_NAME>>.log", replace

global intdir "<<PROJECT_ROOT>>/data/processed/intersections"

local kmvals "0_5 1 2 3 4 5 6 7 8 16"

foreach km of local kmvals {

    import delimited "$intdir/Int_`km'KM_<<PROJECT_NAME>>.csv", clear varnames(1)

    duplicates report grid_id

    * Deduplication: keep earliest milestone year per grid cell
    * Replace <<MILESTONE_YEAR_VAR>> with the actual year column in your CSV
    bysort grid_id (<<MILESTONE_YEAR_VAR>>): keep if _n == 1

    duplicates drop grid_id, force

    export delimited using "$intdir/Int_`km'KM_<<PROJECT_NAME>>_Clean.csv", replace

    display "Done: `km' KM"
}

log close
```

---

## Step 1b-ii — Join all cleaned files to the empty grid (Stata)

Save as: `stata/do/01b_join_grid_<<PROJECT_NAME>>.do`

```stata
clear all
set more off
cap log close
log using "stata/log/01b_join_grid_<<PROJECT_NAME>>.log", replace

global rawdir  "<<PROJECT_ROOT>>/data/raw"
global intdir  "<<PROJECT_ROOT>>/data/processed/intersections"
global dtadir  "<<PROJECT_ROOT>>/stata/dta"

local kmvals "0_5 1 2 3 4 5 6 7 8 16"

* Load the empty grid
import delimited "$rawdir/Grid_DE_Empty.csv", varnames(1) clear

cap confirm variable grid_id
if _rc { rename idm grid_id }
cap drop id

save "$dtadir/lines_grid_<<PROJECT_NAME>>.dta", replace

* Loop: merge each distance band
foreach km of local kmvals {

    import delimited "$intdir/Int_`km'KM_<<PROJECT_NAME>>_Clean.csv", varnames(1) clear

    cap rename <<MILESTONE_YEAR_VAR>>  year_`km'
    cap rename <<INFRA_ID_VAR>>        infra_id_`km'

    merge 1:1 grid_id using "$dtadir/lines_grid_<<PROJECT_NAME>>.dta", nogen

    save "$dtadir/lines_grid_<<PROJECT_NAME>>.dta", replace
}

* Fix 0_5 label
cap rename year_0_5_     year_0_5
cap rename infra_id_0_5_ infra_id_0_5

save "$dtadir/lines_grid_<<PROJECT_NAME>>.dta", replace
export delimited using "$intdir/lines_grid_<<PROJECT_NAME>>.csv", replace

display "FINAL LINES-GRID FILE CREATED"
log close
```

---

## Deduplication logic

For a grid cell inside multiple buffer rings, keep the innermost ring assignment.
Implemented by: sort ascending on milestone year → keep first row per `grid_id`.
The innermost ring always has the earliest event year, so it is automatically retained.

## Common issues

| Problem | Fix |
|---|---|
| CRS mismatch | Reproject both line file and grid to EPSG:3035 before intersecting |
| Grid too large | Set study boundary or use a clipped grid |
| Slow performance | Clip lines to study region first; use ≥16 GB RAM |
| Underground cables included | Filter line layer before buffering |
