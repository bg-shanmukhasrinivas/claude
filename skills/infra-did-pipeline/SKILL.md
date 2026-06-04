---
name: infra-did-pipeline
description: >
  Full three-stage research pipeline for infrastructure econometrics projects in academia.
  Use this skill whenever the user is working on a spatial DiD (difference-in-differences)
  study of infrastructure impacts on property values — including transmission lines, wind farms,
  bioenergy plants, solar fields, roads, railways, or any linear/point infrastructure.
  Trigger on any of: "set up my pipeline", "QGIS buffer", "lines grid", "spatial panel",
  "did_multiplegt_dyn", "DiD setup", "house price panel", "ImmobilienScout", "Microm",
  "buffer intersection", "pre/post analysis", "event study Stata", "create do files",
  "HK_SUF", "ergg_1km", "ln_sqmprice", "master panel", "treatment dummies",
  or when the user describes a workflow involving QGIS spatial prep → Stata panel → DiD estimation.
  Also trigger proactively when a new infrastructure project is being started from scratch.
---

# Infrastructure DiD Pipeline

This skill guides you through the complete three-stage econometric pipeline used for
infrastructure impact studies. It is project-agnostic — supply the project parameters
at the start and the skill generates all QGIS scripts and Stata do-files for your project.

## Stage overview

| Stage | Tool | Input | Output |
|---|---|---|---|
| 1a | PyQGIS | Buffer shapefiles + empty 1km² grid | One intersection CSV per distance band |
| 1b | Stata (2 do-files) | Intersection CSVs | `lines_grid_<<PROJECT>>.dta` — deduplicated, one row per grid cell |
| 2 | Stata (4 do-files) | HK_SUF*.dta + Microm + lines_grid | `master_<<PROJECT>>.dta` — property × year panel |
| 3 | Stata (2 do-files) | master panel | DiD + TWFE results, pre/post 2011 split |

---

## Step 0 — Collect project parameters

Before generating any code, confirm these inputs with the user. Pre-fill from context if available.

```
PROJECT PARAMETERS
 1. Project name (used as file/variable prefix, no spaces):
 2. Infrastructure type (e.g. transmission lines, wind farms):
 3. Milestone abbreviations and their meaning
    (default for lines: et=FSPD, con=construction, pfb=PAD, pa, pfv, bfpb, ak, bfpv):
 4. Buffer distances in km [default: 0.5, 1, 2, 3, 4, 5, 6, 7, 8, 16]:
 5. Treatment band threshold (e.g. ≤5 km):
 6. Control band outer limit (e.g. 5–20 km):
 7. Study period start year – end year (e.g. 2007–2024):
 8. Number of HK_SUF files (e.g. 16 → HK_SUF1.dta … HK_SUF16.dta):
 9. Microm file name (e.g. microm_panelSUF_05-22.dta):
10. Project root folder path:
11. Key milestones to run DiD on (e.g. "et con pfb"):
12. Pre/post policy split year (default: 2011 for §5 StromNEV):
```

Echo back the confirmed parameters before generating any code.

---

## Stage 1 — QGIS Spatial Pipeline

Read `references/stage1_qgis.md` for the full PyQGIS script and Stata cleaning templates.

### What this stage does

**Step 1a — QGIS (Python console):**
1. Assumes buffers already exist as shapefiles (one per distance band)
2. Loops over distances → runs `native:intersection` with the 1 km² INSPIRE grid
3. Exports one CSV per distance band to `data/processed/intersections/`

**Step 1b — Stata (two do-files, `01a` and `01b`):**
4. `01a_clean_intersections`: per-band deduplication —
   `bysort grid_id (milestone_year_var): keep if _n==1`
   keeps the earliest year per grid cell (innermost ring wins)
5. `01b_join_grid`: merges all cleaned band files onto the empty grid, producing
   `stata/dta/lines_grid_<<PROJECT>>.dta`

### Key note on deduplication
Deduplication is done in **Stata**, not in QGIS. Sort ascending by the milestone
year variable and keep the first row per `grid_id`. A cell in the innermost ring has
the earliest event year, so it is automatically kept.

---

## Stage 2 — Stata Pre-processing & Panel Construction

Read `references/stage2_stata_panel.md` for the full do-file templates and variable reference.

### Do-file sequence (save each to `stata/do/`):

| File | Purpose |
|---|---|
| `02_prep_lines_panel_<<PROJECT>>.do` | Import lines-grid, parse `grid_id` (INSPIRE string → numeric), expand to panel, generate treatment dummies |
| `03_prep_house_prices_<<PROJECT>>.do` | Append `HK_SUF*.dta` files, rename variables, use `edate=ym(ejahr,emonat)` for year, clean, save yearly + monthly |
| `04_prep_sociodemo_<<PROJECT>>.do` | Clean Microm panel: rename r1_* variables, aggregate age groups, parse `r1_id` → `grid_id` |
| `05_merge_master_panel_<<PROJECT>>.do` | Merge all three on `grid_id × year`, generate `urban=(population>=150)`, save master |

### Critical variable facts
- `grid_id` parsed: `substr(x,1,4)+substr(x,6,4)` → destring, drop negatives
- Outcome in DiD: `ln_sqmprice = ln(price/living_space)` — computed in Stage 3 before collapse
- Panel for DiD: collapse to `grid_id × year` before running `did_multiplegt_dyn`

---

## Stage 3 — Dynamic DiD Estimation

Read `references/stage3_did.md` for the full do-file templates.

### Do-file sequence:

| File | Purpose |
|---|---|
| `06_did_<<PROJECT>>.do` | Compute `ln_sqmprice`, collapse to grid×year, build control dummies, run `did_multiplegt_dyn` with all control sets + TWFE via `areg` |
| `07_split_2011_<<PROJECT>>.do` | Pre/post 2011 split DiD — tests impact of §5 StromNEV financial compensation law |

### Core model
```stata
did_multiplegt_dyn ln_sqmprice grid_id year var_i_y1, ///
    controls($c9) cluster(grid_id) placebo(3) effects(3) graph_off
```

### Control sets
- `$controls` = `living_space rooms urban`
- `$c7` = `urban population share_alt nbuilding foreign r1_mba_a_haushalt r1_mba_a_gewerbe`
- `$c9` = `living_space rooms population year_construction_house share_alt nbuilding foreign r1_mba_a_haushalt r1_mba_a_gewerbe`

---

## File placement

| File type | Folder |
|---|---|
| PyQGIS `.py` | `qgis/` |
| Stata `.do` | `stata/do/` |
| Stata `.log` | `stata/log/` |
| `.dta` files | `stata/dta/` |
| Tables | `results/tables/` |
| Figures | `results/figures/` |
| Robustness | `results/robustness/` |

---

## Reuse across projects

Only these things change: infrastructure file, milestone names, buffer distances,
treatment/control thresholds, number of HK_SUF files, Microm filename, study period.
Everything else is identical. Collect fresh parameters in Step 0 and regenerate.
