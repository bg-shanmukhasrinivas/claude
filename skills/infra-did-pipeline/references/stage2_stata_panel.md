# Stage 2 — Stata Pre-processing & Panel Construction Reference

---

## 02_prep_lines_panel_<<PROJECT_NAME>>.do

```stata
clear all
capture log close
log using "stata/log/02_prep_lines_panel_<<PROJECT_NAME>>.log", append
set more off

global dtadir "<<PROJECT_ROOT>>/stata/dta"

* Import lines-grid from Stage 1
import delimited "<<PROJECT_ROOT>>/data/processed/intersections/lines_grid_<<PROJECT_NAME>>.csv", ///
    clear varnames(1)

save "$dtadir/DE_Lines_<<PROJECT_NAME>>.dta", replace

* Parse INSPIRE grid_id: "1000E4321N3456" → numeric
rename grid_id grid_xxxx_xxxx
gen gridstring = substr(grid_xxxx_xxxx, 1, 4) + substr(grid_xxxx_xxxx, 6, 4)
destring gridstring, gen(grid)
gen byte notnumeric = real(gridstring) == .
drop if notnumeric == 1
drop if grid < 0
rename grid grid_id
order grid_id
drop grid_xxxx_xxxx gridstring notnumeric

duplicates report grid_id

* Expand to balanced panel
gen start_year = <<STUDY_START>>
gen end_year   = <<STUDY_END>>
expand end_year - start_year + 1
bysort grid_id: gen year = start_year + _n - 1
format year %ty

order grid_id year
sort  grid_id year
duplicates report grid_id year, detail

* Generate treatment dummies for all milestones × distances × year variants
* Milestones: et=FSPD, con=construction, pfb=PAD, pa, pfv, bfpb, ak, bfpv
* dummy=1 once the milestone year for that cell has been reached or passed
foreach var in et con pfb pa pfv bfpb ak bfpv {
    foreach dist in 05 1 2 3 4 5 6 7 8 16 {

        cap gen `var'_`dist'_y1 = 0
        by grid_id (year): replace `var'_`dist'_y1 = 1 ///
            if `var'_year1_`dist' <= year & `var'_year1_`dist' != .

        cap gen `var'_`dist'_y2 = 0
        by grid_id (year): replace `var'_`dist'_y2 = 1 ///
            if `var'_year2_`dist' <= year & `var'_year2_`dist' != .
    }
}

xtset grid_id year
order grid_id year con_* pfb_* et_* pa_* pfv_* bfpb_* ak_* bfpv_*

save "$dtadir/lines_panel_<<PROJECT_NAME>>.dta", replace
log close
```

---

## 03_prep_house_prices_<<PROJECT_NAME>>.do

Key facts:
- Files: `HK_SUF1.dta` … `HK_SUF<<N>>.dta` — append all
- Date: use **end of advertisement** `edate = ym(ejahr, emonat)` — not start date
- Grid ID: `ergg_1km` — same INSPIRE string parsing as lines grid
- Outcome: `sqmprice = kaufpreis/wohnflaeche` → `ln_sqmprice = ln(sqmprice)`

```stata
clear all
capture log close
log using "stata/log/03_prep_house_prices_<<PROJECT_NAME>>.log", append
set more off

global rawdir "<<PROJECT_ROOT>>/data/raw/house_prices"
global dtadir "<<PROJECT_ROOT>>/stata/dta"

* Append all SUF files
use "$rawdir/HK_SUF1.dta", clear
forvalues i = 2/<<N_SUF_FILES>> {
    append using "$rawdir/HK_SUF`i'.dta"
}
save "$dtadir/house_raw_<<PROJECT_NAME>>.dta", replace

* Parse grid_id
drop if ergg_1km == "-9"
drop if ergg_1km == "-11"
gen gridstring = substr(ergg_1km, 1, 4) + substr(ergg_1km, 6, 4)
destring gridstring, gen(grid)
gen byte notnumeric = real(gridstring) == .
drop if notnumeric == 1
destring gridstring, gen(gridvar)
drop if gridvar < 0
rename gridvar grid_id
drop ergg_1km notnumeric

* Rename to English
rename obid              obj_id
rename kaufpreis         price
rename zimmeranzahl      rooms
rename immobilientyp     typ_realestate
rename denkmalobjekt     memorial
rename kategorie_Haus    house_typ
rename baujahr           year_construction
rename wohnflaeche       living_space
rename grundstuecksflaeche plot_size
rename gid2015           municipality_id_15
rename gid2019           municipality_id_19
rename kid2015           district_id_15
rename kid2019           district_id_19
rename blid              state

* Drop unused variables
drop mietekalt mietewarm nebenkosten mieteinnahmenpromonat heizkosten ///
    letzte_modernisierung nutzflaeche etage anzahletagen nebenraeume ///
    schlafzimmer badezimmer parkplatzpreis wohngeld ev_kennwert ///
    laufzeittage hits click_schnellkontakte click_customer ///
    click_weitersagen click_url aufzug balkon betreut einbaukueche ///
    einliegerwohnung ev_wwenthalten ferienhaus foerderung gaestewc ///
    garten heizkosten_in_wm_enthalten kaufvermietet keller parkplatz ///
    rollstuhlgerecht bauphase ausstattung energieeffizienzklasse ///
    energieausweistyp haustier_erlaubt heizungsart kategorie_Wohnung ///
    objektzustand bef1 bef2 bef3 bef4 bef5 bef6 bef7 bef8 bef9 bef10 ///
    anbieter erg_amd lieferung kid_updated gid_updated spell

* Date: use end of advertisement
gen edate = ym(ejahr, emonat)
format edate %tm
rename edate mdate
gen year  = yofd(dofm(mdate))
gen month = month(dofm(mdate))
drop ajahr amonat ejahr emonat

keep if inrange(year, <<STUDY_START>>, <<STUDY_END>>)
order grid_id obj_id year month price year_construction living_space ///
    plot_size rooms house_typ memorial municipality_id_15 municipality_id_19 ///
    district_id_15 district_id_19 state mdate

save "$dtadir/house_raw_<<PROJECT_NAME>>.dta", replace

********************************************************************************
* YEARLY
********************************************************************************
use "$dtadir/house_raw_<<PROJECT_NAME>>.dta", clear

collapse (mean) price year_construction living_space plot_size rooms ///
    typ_realestate memorial house_typ municipality_id_15 district_id_15 ///
    state uniqueID_gen dupID_gen municipality_id_19 district_id_19 ///
    (first) plz gridstring, by(grid_id obj_id year)

* Clean
drop if price < 20000 | price > 2000000
drop if year_construction >= <<STUDY_END>>
rename year_construction year_construction_
gen year_construction_house = round(year_construction_)
drop year_construction_
replace year_construction_house = . if year_construction_house < 1900
replace living_space = . if living_space <= 0
drop if living_space < 40 | living_space > 800
replace plot_size = . if plot_size <= 0
replace rooms = . if rooms <= 0
rename rooms rooms_
gen rooms = round(rooms_)
drop rooms_
replace rooms = . if rooms <= 0
drop if rooms < 1 | rooms > 20
rename house_typ house_typ_
gen house_typ = round(house_typ_)
replace house_typ = . if house_typ <= 0
drop house_typ_
replace municipality_id_15 = . if municipality_id_15 < 0
replace municipality_id_19 = . if municipality_id_19 < 0
replace district_id_15     = . if district_id_15 < 0
replace district_id_19     = . if district_id_19 < 0
drop typ_realestate

duplicates tag obj_id year, gen(DOPP)
sort DOPP obj_id year
duplicates drop obj_id year, force
drop uniqueID_gen dupID_gen DOPP

save "$dtadir/house_yearly_<<PROJECT_NAME>>.dta", replace

********************************************************************************
* MONTHLY (same cleaning — replace by(grid_id obj_id year) with year month)
********************************************************************************
use "$dtadir/house_raw_<<PROJECT_NAME>>.dta", clear

collapse (mean) plz price year_construction living_space plot_size rooms ///
    typ_realestate memorial house_typ municipality_id_15 district_id_15 ///
    state uniqueID_gen dupID_gen municipality_id_19 district_id_19 ///
    (first) gridstring, by(grid_id obj_id year month)

* [Apply same cleaning block as yearly above]

duplicates tag obj_id year month, gen(DOPP)
sort DOPP obj_id year month
duplicates drop obj_id year month, force
drop uniqueID_gen dupID_gen DOPP

save "$dtadir/house_monthly_<<PROJECT_NAME>>.dta", replace
log close
```

---

## 04_prep_sociodemo_<<PROJECT_NAME>>.do

Source: **Microm** (`microm_panelSUF_*.dta`) — all variables prefixed `r1_`

```stata
clear all
capture log close
log using "stata/log/04_prep_sociodemo_<<PROJECT_NAME>>.log", append
set more off

global rawdir "<<PROJECT_ROOT>>/data/raw/microm"
global dtadir "<<PROJECT_ROOT>>/stata/dta"

use "$rawdir/microm_panelSUF_<<YEARS>>.dta", clear

* Drop large variable blocks
drop r1_mpm_p_* r1_mps_p_* r1_met_p_* r1_mri_p_risiko_*
drop r1_mpa_p_* r1_mmo_p_saldo_* r1_mmo_p_volumen_* r1_mmo_p_fluktu_*
drop r1_mas_p_beitrag_* r1_mas_p_berufsuv_* r1_mas_p_infoonlvers_* ///
    r1_mas_p_kaufonlvers_* r1_mas_p_krankzuv_* r1_mas_p_kuendige_2 ///
    r1_mas_p_kuendige_3 r1_mas_p_kuendige_4 r1_mas_p_kuendige_5 ///
    r1_mas_p_kuendige_6 r1_mas_p_kuendige_7 r1_mas_p_kuendige_8 ///
    r1_mas_p_kuendige_9 r1_mas_p_leben_* r1_mas_p_pkrankv_* r1_mas_p_prentenv_*
drop r1_mso_p_singles r1_mso_p_paare r1_mso_p_familien r1_mso_w_kinder
drop r1_mbe_p_haustyp_*

* Rename key variables
rename r1_ewa_a_gesamt  population
rename r1_kkr_w_summe   purpower
rename r1_mso_p_ausland foreign
rename r1_alq_p_quote   alquote
rename r1_mba_a_haeuser nbuilding

drop if population <= 0

* Aggregate age groups
egen share_0_20 = rowtotal(r1_eag_p_m00bis03 r1_eag_p_m03bis06 ///
    r1_eag_p_m06bis10 r1_eag_p_m10bis15 r1_eag_p_m15bis18 r1_eag_p_m18bis20 ///
    r1_eag_p_w00bis03 r1_eag_p_w03bis06 r1_eag_p_w06bis10 r1_eag_p_w10bis15 ///
    r1_eag_p_w15bis18 r1_eag_p_w18bis20)
egen share_20_35 = rowtotal(r1_eag_p_m20bis25 r1_eag_p_m25bis30 ///
    r1_eag_p_w20bis25 r1_eag_p_w25bis30 r1_eag_p_m30bis35)
egen share_35_45 = rowtotal(r1_eag_p_m35bis40 r1_eag_p_w40bis45)
egen share_45_55 = rowtotal(r1_eag_p_m45bis50 r1_eag_p_w50bis55)
egen share_55_65 = rowtotal(r1_eag_p_m55bis60 r1_eag_p_w60bis65)
egen share_65_100 = rowtotal(r1_eag_p_w65bis75 r1_eag_p_w75undgr)
drop r1_eag_p_*

* Parse grid_id from r1_id
drop if r1_id == "-9"
drop if r1_id == "-11"
gen gridstring = substr(r1_id, 1, 4) + substr(r1_id, 6, 4)
destring gridstring, gen(grid)
gen byte notnumeric = real(gridstring) == .
drop if notnumeric == 1
destring gridstring, gen(gridvar)
drop if gridvar < 0
rename gridvar grid_id
drop r1_id notnumeric gridstring

keep if inrange(year, <<STUDY_START>>, <<STUDY_END>>)
duplicates report grid_id year
order grid_id year

save "$dtadir/sociodemo_<<PROJECT_NAME>>.dta", replace
log close
```

---

## 05_merge_master_panel_<<PROJECT_NAME>>.do

```stata
clear all
capture log close
log using "stata/log/05_merge_master_panel_<<PROJECT_NAME>>.log", append
set more off

global dtadir "<<PROJECT_ROOT>>/stata/dta"

use "$dtadir/house_yearly_<<PROJECT_NAME>>.dta", clear
xtset obj_id year

merge m:1 grid_id year using "$dtadir/lines_panel_<<PROJECT_NAME>>.dta"
drop if _merge == 2
drop _merge

merge m:1 grid_id year using "$dtadir/sociodemo_<<PROJECT_NAME>>.dta"
drop if _merge == 2
drop _merge

* Urban indicator
gen urban = 0
replace urban = 1 if population >= 150

duplicates report obj_id year
sort grid_id obj_id year

save "$dtadir/master_<<PROJECT_NAME>>.dta", replace
log close
```

---

## Variable reference card

| Final name | Raw variable | Source |
|---|---|---|
| `grid_id` | `ergg_1km` (parsed) | House prices |
| `grid_id` | `r1_id` (parsed) | Microm |
| `price` | `kaufpreis` | House prices |
| `living_space` | `wohnflaeche` | House prices |
| `rooms` | `zimmeranzahl` | House prices |
| `plot_size` | `grundstuecksflaeche` | House prices |
| `house_typ` | `kategorie_Haus` (rounded) | House prices |
| `year_construction_house` | `baujahr` (rounded) | House prices |
| `year` | `ym(ejahr,emonat)` end date | House prices |
| `population` | `r1_ewa_a_gesamt` | Microm |
| `purpower` | `r1_kkr_w_summe` | Microm |
| `foreign` | `r1_mso_p_ausland` | Microm |
| `alquote` | `r1_alq_p_quote` | Microm |
| `nbuilding` | `r1_mba_a_haeuser` | Microm |
| `share_0_20`…`share_65_100` | `r1_eag_p_*` aggregated | Microm |
| `urban` | `population >= 150` | Computed |
