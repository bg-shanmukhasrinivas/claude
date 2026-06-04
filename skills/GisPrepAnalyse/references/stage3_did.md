# Stage 3 — Dynamic DiD Estimation Reference

## Key design choices

- **Outcome**: `ln_sqmprice = ln(price/living_space)` — computed before collapse
- **Panel unit for DiD**: `grid_id` — collapse to grid×year means before running DiD
- **Collapse**: property chars = mean; treatment dummies = max; by `obj_id year`
- **Control groups**: ring subtraction — `control_5to20 = (var_20==1 & var_5==0)`
- **Three control sets**: `$controls`, `$c7`, `$c9`
- **Both TWFE and did_multiplegt_dyn** are run
- **y1/y2**: first and second occurrence of each milestone

---

## 06_did_<<PROJECT_NAME>>.do

```stata
clear all
capture log close
log using "stata/log/06_did_<<PROJECT_NAME>>.log", append
set more off

global dtadir "<<PROJECT_ROOT>>/stata/dta"

cap which did_multiplegt_dyn
if _rc ssc install did_multiplegt_dyn
cap which estout
if _rc ssc install estout

use "$dtadir/master_<<PROJECT_NAME>>.dta", clear

* Outcome variables
gen ln_price    = ln(price)
gen sqmprice    = price / living_space
gen ln_sqmprice = ln(sqmprice)

* Age share aggregates
bysort grid_id: gen share_jung   = share_0_20 + share_20_35
bysort grid_id: gen share_mittel = share_35_45 + share_45_55 + share_55_65
bysort grid_id: gen share_alt    = share_65_100

* Collapse to grid × year
collapse ///
    (mean) ln_price ln_sqmprice sqmprice living_space rooms plot_size ///
           population year_construction_house house_typ ///
           share_jung share_mittel share_alt nbuilding ///
           r1_mba_a_haushalt r1_mba_a_gewerbe urban foreign ///
    (max)  *_y1 *_y2 ///
    (first) grid_id, by(obj_id year)

save "$dtadir/master_collapsed_<<PROJECT_NAME>>.dta", replace


use "$dtadir/master_collapsed_<<PROJECT_NAME>>.dta", clear

* Build control group dummies
foreach var in con et pfb pa pfv bfpb ak bfpv {

    gen `var'_control_5_y1 = (`var'_5_y1 == 0)
    gen `var'_control_5_y2 = (`var'_5_y2 == 0)

    gen `var'_control_5to10_y1 = 0
    replace `var'_control_5to10_y1 = 1 if (`var'_10_y1==1 & `var'_5_y1==0)
    gen `var'_control_5to10_y2 = 0
    replace `var'_control_5to10_y2 = 1 if (`var'_10_y2==1 & `var'_5_y2==0)

    gen `var'_control_5to20_y1 = 0
    replace `var'_control_5to20_y1 = 1 if (`var'_20_y1==1 & `var'_5_y1==0)
    gen `var'_control_5to20_y2 = 0
    replace `var'_control_5to20_y2 = 1 if (`var'_20_y2==1 & `var'_5_y2==0)
}

order grid_id obj_id year
sort  grid_id obj_id year

* Verify treatment distribution
foreach var in et con pfb pa pfv bfpb ak bfpv {
    foreach suffix in y1 y2 {
        tab `var'_2_`suffix'  `var'_5_`suffix',  m
        tab `var'_5_`suffix'  `var'_10_`suffix', m
        tab `var'_10_`suffix' `var'_20_`suffix', m
    }
}

xtset obj_id year

* Control variable sets
global controls living_space rooms urban
global c7       urban population share_alt nbuilding foreign ///
                r1_mba_a_haushalt r1_mba_a_gewerbe
global c9       living_space rooms population year_construction_house ///
                share_alt nbuilding foreign r1_mba_a_haushalt r1_mba_a_gewerbe

********************************************************************************
* DID_MULTIPLEGT_DYN — Main specification (control: 5–20 km)
********************************************************************************

foreach var in <<MILESTONE_LIST>> {
    foreach i in 05 1 2 3 4 5 {

        preserve
            keep if `var'_`i'_y1==1 | `var'_control_5to20_y1==1
            did_multiplegt_dyn ln_sqmprice grid_id year `var'_`i'_y1, ///
                cluster(grid_id) placebo(3) effects(3) graph_off
        restore

        preserve
            keep if `var'_`i'_y1==1 | `var'_control_5to20_y1==1
            did_multiplegt_dyn ln_sqmprice grid_id year `var'_`i'_y1, ///
                controls($controls) cluster(grid_id) placebo(3) effects(3) graph_off
        restore

        preserve
            keep if `var'_`i'_y1==1 | `var'_control_5to20_y1==1
            did_multiplegt_dyn ln_sqmprice grid_id year `var'_`i'_y1, ///
                controls($c7) cluster(grid_id) placebo(3) effects(3) graph_off
        restore

        preserve
            keep if `var'_`i'_y1==1 | `var'_control_5to20_y1==1
            did_multiplegt_dyn ln_sqmprice grid_id year `var'_`i'_y1, ///
                controls($c9) cluster(grid_id) placebo(3) effects(3) graph_off
        restore
    }
}

********************************************************************************
* ROBUSTNESS: Narrow control group (5–10 km)
********************************************************************************

foreach var in <<MILESTONE_LIST>> {
    foreach i in 05 1 2 3 4 5 {
        preserve
            keep if `var'_`i'_y1==1 | `var'_control_5to10_y1==1
            did_multiplegt_dyn ln_sqmprice grid_id year `var'_`i'_y1, ///
                controls($c9) cluster(grid_id) placebo(3) effects(3) graph_off
        restore
    }
}

********************************************************************************
* TWFE — Two-way fixed effects via areg
********************************************************************************

eststo clear

foreach var in <<MILESTONE_LIST>> {
    foreach i in 05 1 2 3 4 5 {
        preserve
            keep if `var'_`i'_y1==1 | `var'_control_5to20_y1==1
            gen treat = (`var'_`i'_y1 == 1)
            eststo: areg ln_sqmprice treat i.year, ///
                absorb(grid_id) cluster(grid_id) robust
        restore
    }
}

log close
```

---

## 07_split_2011_<<PROJECT_NAME>>.do

```stata
clear all
capture log close
log using "stata/log/07_split_2011_<<PROJECT_NAME>>.log", append
set more off

global dtadir "<<PROJECT_ROOT>>/stata/dta"

local cutoff = 2011   // §5 StromNEV amended 28 June 2011

use "$dtadir/master_collapsed_<<PROJECT_NAME>>.dta", clear

global controls living_space rooms urban
global c9       living_space rooms population year_construction_house ///
                share_alt nbuilding foreign r1_mba_a_haushalt r1_mba_a_gewerbe

foreach var in con et pfb pa pfv bfpb ak bfpv {
    cap gen `var'_control_5to20_y1 = 0
    cap replace `var'_control_5to20_y1 = 1 if (`var'_20_y1==1 & `var'_5_y1==0)
}

foreach var in <<KEY_MILESTONES>> {
    foreach i in 05 1 2 3 4 5 {

        * PRE-2011: milestone occurred before compensation law
        preserve
            keep if (`var'_`i'_y1==1 & `var'_year1_`i' < `cutoff') ///
                  | `var'_control_5to20_y1==1
            did_multiplegt_dyn ln_sqmprice grid_id year `var'_`i'_y1, ///
                controls($c9) cluster(grid_id) placebo(3) effects(3) graph_off
        restore

        * POST-2011: milestone occurred after compensation law
        preserve
            keep if (`var'_`i'_y1==1 & `var'_year1_`i' >= `cutoff') ///
                  | `var'_control_5to20_y1==1
            did_multiplegt_dyn ln_sqmprice grid_id year `var'_`i'_y1, ///
                controls($c9) cluster(grid_id) placebo(3) effects(3) graph_off
        restore
    }
}

log close
```

---

## Milestone abbreviation reference

| Abbrev | Meaning | German |
|---|---|---|
| `et` | Federal Sector Planning Decision | Erörterungstermin |
| `con` | Construction start | Baubeginn |
| `pfb` | Plan Approval Decision | Planfeststellungsbeschluss |
| `pa` | Plan approval | Plangenehmigung |
| `pfv` | Planning procedure start | Planfeststellungsverfahren |
| `bfpb` | Federal Sector Planning confirmed | Bundesfachplanung beschlossen |
| `ak` | Application for notice | Antrag auf Kenntnis |
| `bfpv` | Federal Sector Planning procedure | Bundesfachplanung verfahren |

## Control variable sets

| Global | Variables | Use |
|---|---|---|
| `$controls` | `living_space rooms urban` | Minimal |
| `$c7` | `urban population share_alt nbuilding foreign r1_mba_a_haushalt r1_mba_a_gewerbe` | Demographics |
| `$c9` | `living_space rooms population year_construction_house share_alt nbuilding foreign r1_mba_a_haushalt r1_mba_a_gewerbe` | **Main spec** |

## Required packages
```stata
ssc install did_multiplegt_dyn
ssc install estout
```
