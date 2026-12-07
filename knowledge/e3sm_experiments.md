# E3SM Experiments Knowledge Base

Record of E3SM experiments planned, executed, and their outcomes.

## Format

Each experiment entry should include:
- Date planned/executed
- Science question/hypothesis
- Configuration (compset, resolution, machine)
- Key namelist or XML modifications
- Results or status
- Lessons learned
- Links to related experiments

---

## Experiments

### [2026-07-26] Knowledge Base Initialization

**Context:** Setting up the scientific assistant knowledge base.

**Note:** This file will be populated as experiments are planned and executed.

---

## Templates

### Planning Template
```markdown
## [YYYY-MM-DD] Experiment Name

**Science Question:** What hypothesis is being tested?

**Configuration:**
- Compset: [name and rationale]
- Resolution: [choice and reasoning]
- Machine: [computing platform]
- Case name: [CASENAME]
- Run length: [simulation period]

**Modifications:**
- Namelist changes: [if any]
- XML variable changes: [if any]
- Code modifications: [components and files]

**Expected Outcomes:**
[What variables/outputs to analyze]

**Status:** Planned | Running | Complete | Failed

**Related Experiments:**
[Links to similar experiments]
```

### Results Template
```markdown
## [YYYY-MM-DD] Experiment Name - Results

**Outcomes:**
- [Key findings]
- [Performance metrics]
- [Unexpected behaviors]

**Data Location:**
- Run directory: [path]
- Archive: [path]

**Analysis:**
[Scientific interpretation]

**Lessons Learned:**
- [What worked well]
- [What to improve]
- [Suggestions for future experiments]

**Follow-up Questions:**
[Areas to explore further]
```

## [2026-11-29] E3SMv3 data catalog on Chrysalis (/lcrc/group/e3sm2)

**Context:** Cross-referenced docs v3 simulation table (57 sims) with raw data on Chrysalis.
**Key Information:**
- Catalog: ON CHRYSALIS at /home/jacob/e3sm_v3_catalog/E3SMv3_chrysalis_catalog.{md,csv,json} (NOT on laptop; dir + scan_scripts/ confirmed via endpoint 2026-11-29; uxarray tools list only netCDF, so read the text files via SSH); regenerate with build_catalog_md.py (+ scan_scripts/)
- 53 RAW, 2 POST-ONLY (v3.LR.piControl, hist-GHG_0101), 2 missing (hist-GHG_0151/0201); ~677 TB
- Primary locations: ac.wlin/E3SMv3 (DECK, historical 25 members, hist-xGHG-xaer, AMIP/), ac.kai.zhang/E3SMv3 (hist-aer, piClim-*), ac.qtang/E3SMv3 (RRM AMIP, LR/RRM_ensemble)
- 12 LE members (0111,0121,0131,0141,0161,0171,0181,0191,0211,0241,0271,0301) have lnd/ocn/rof only 2025–2050
- Undocumented: SSP370 ensembles (bharrop/wagman/smahajan), v3.HR.control-1950 & hist-1950 (ac.jwolfe/E3SMv3_dev)
- [2026-11-29 update] Diagnostics: /lcrc/group/e3sm/public_html/diagnostic_output (web: https://web.lcrc.anl.gov/public/e3sm/diagnostic_output/...). Curated set in diagnostics_archive/production/{v3.LR/*, v3.*RRM*.amip_0101} (34 sims). LE members only in wlin/E3SMv3/. piControl (0001-0500) and hist-GHG diags exist even though raw data is gone. PMP for all LE in ac.szhang/e3sm-pcmdi-le. No diags for amip_bonus, LR/RRM_ensemble.
- [2026-11-29] Pitfall: ac.golaz/E3SMv3/v3.LR.historical_{0121,0231,0261} hold only archive/{logs,rest} + empty zstash — no history output. For flux analysis use ac.wlin/E3SMv3 historical members.

## [2026-11-29] Analysis: E3SMv3 LR tropical Pacific surface fluxes (hist_0101 vs amip_0101)

**Data:** zppy 180x360_aave 30yr ANN climo 1985-2014:
- /lcrc/group/e3sm2/ac.wlin/E3SMv3/v3.LR.historical_0101/post/atm/180x360_aave/clim/30yr/
- /lcrc/group/e3sm2/ac.wlin/E3SMv3/AMIP/v3.LR.amip_0101/post/atm/180x360_aave/clim/30yr/
- Obs (E3SM Diags, same 1° grid except ERA5 0.25° and GPCP_OAFlux 2.5°):
  /lcrc/group/e3sm/diagnostics/observations/Atm/climatology/{OAFlux (1980-2004), ceres_ebaf_surface_v4.1 (2001-2018), ERA5 (1979-2019), GPCP_OAFLux (1979-2013, PminusE)}
**Script/outputs:** script + summary md in Chrysalis ~/tpflux/ and laptop ~/e3sm_analysis/tp_flux_v3LR/. Figures ONLY on public_html: https://web.lcrc.anl.gov/public/e3sm/jacob/v3LR-180x360_sfcflux-{bias-maps-hist-amip,equatorial-profiles-2S2N,meridional-profiles-180-270E}_tropPac_20261129.png (script now saves there directly via pubsave()).
Env: `source /lcrc/soft/climate/e3sm-unified/load_latest_e3sm_unified_chrysalis.sh`.
**Key results (30S-30N, 120E-70W, ocean; + into ocean):**
- LH: model −137 vs OAFlux −117 (bias −20) vs ERA5 −132 (bias −5). Reference choice dominates.
- Qnet: model 10.5 (hist) / 12.5 (amip) vs CERES+OAFlux 43 vs ERA5 19 W/m².
- Pattern r 0.85-0.97 for all fields; AMIP > hist in every field.
- Coupling (hist−amip) cuts Qnet off-equator by 13-20 W/m² (warm pool 7 vs 20, ITCZ 5 vs 26, Liu dbl-ITCZ box 12 vs 30), mainly stronger LH in hist.
- Cold tongue SWnet: hist 228, amip 238, CERES 246 → coupled run loses ~10 W/m² SW.
- Equatorial taux too strong in central Pacific (−0.062 vs ERA5 −0.052 at ~210E) in BOTH hist and amip → atmosphere-origin.
- Equatorial P: hist dries too far west (160-200E) vs amip/ERA5 → consistent with westward cold tongue extension (SST not yet checked).
**Caveats:** single member; mismatched obs periods; GPCP-OAFlux mixes P and E products; ERA5 regridded via 4x4 box mean + interp (not conservative); CERES sfc fluxes are model-derived.
**Next:** TS/SST bias (hist vs HadISST/ERSST), seasonal cycle, ensemble spread (13 complete hist members), TAO/TRITON point comparison.

## [2026-11-29] Analysis: E3SMv3 LR tropical Pacific SST bias (hist_0101 vs HadISST_CL)

**Data:** hist_0101 TS (ocean, ICEFRAC<0.05) 1985-2014 zppy 180x360 climo vs
/lcrc/group/e3sm/diagnostics/observations/Atm/climatology/HadISST_CL (1982-2011; ANN/seasons/months; vars latitude/longitude/sst in °C).
AMIP TS - HadISST ≈ 0 (±0.1) → reference + masking consistent.
**Script:** ~/tpflux/tp_sst_eval.py (Chrysalis) + laptop ~/e3sm_analysis/tp_flux_v3LR/; summary tp_sst_summary.md.
**Figures (public_html only):** https://web.lcrc.anl.gov/public/e3sm/jacob/v3LR-180x360_SST-{bias-map-hist-HadISST,equatorial-seasonal-hist-HadISST}_tropPac_20261129.png
**Key results:**
- Classic excessive/westward cold tongue: Niño3.4 −0.62, Niño3 −0.59, Niño4 −0.25 °C; equatorial bias max ≈ −1.3 °C at 240-250E (ANN), −1.8 °C in JJA/SON.
- Isotherms displaced ~10-12° west (28°C: 184 vs 194E; 26°C: 212 vs 224E); SST minimum 23.3 °C at 252E vs 24.3 °C at 268E.
- Zonal gradient too strong: 5.97 vs 4.82 °C. Warm pool +0.52, N-ITCZ band +0.46.
- Meridional asymmetry (N−S, 180-270E) DOUBLED: 1.31 vs 0.66 °C → not a symmetric double-ITCZ SST bias. Dbl-ITCZ box only +0.16.
- Peru/Ecuador coastal warm bias (+1.5-2 °C east of ~268E), typical of coarse-res coastal upwelling/stratocumulus deficit.
- Seasonality: cold bias largest SON/JJA, smallest DJF/MAM (exaggerated cold-season cooling, too-strong annual cycle in east).
- Coupling-induced flux (hist−amip) vs SST bias pattern r: LHFLX(up) +0.75, Qnet(into ocean) −0.68 → fluxes DAMP the SST bias (consequence, not cause), as in Si et al. 2023 / Li & Xie 2014.
- Combined with AMIP-shared too-strong central-equatorial trades (~−0.062 vs −0.052 N/m²): consistent with atmosphere-origin wind bias amplified by Bjerknes feedback; JJA/SON peak hints at TIW/mixing deficiencies (Wu et al. 2026). Ocean heat budget not yet checked.

## [2026-11-29] Analysis: 13-member ensemble robustness of v3 LR tropical Pacific SST/flux biases

**Data:** 13 complete hist members (0051,0091,0101,0151,0201,0221,0231,0251,0261,0281,0291,0311,0321) + AMIP 0101/0151/0201, all at
/lcrc/group/e3sm2/ac.wlin/E3SMv3/[AMIP/]v3.LR.<run>_<m>/post/atm/180x360_aave/clim/30yr/*_1985*_2014*_climo.nc (all present).
**Script:** ~/tpflux/tp_ens_eval.py (Chrysalis, ~95 s on login node) + laptop copy; summary tp_ens_summary.md.
**Figures (public_html):** https://web.lcrc.anl.gov/public/e3sm/jacob/v3LR-180x360_ens13-{robust-bias-maps,equatorial-spaghetti-SST-taux,meridional-envelope}_tropPac_20261129.png
**Key results:**
- Biases are overwhelmingly STRUCTURAL: inter-member pattern r of bias 0.96-0.99; ens-mean RMSE ≈ single-member RMSE; median σ_ens tiny (SST 0.08 °C, LH 1.1 W/m², Qnet 1.3 W/m²). 72-86% of area robust (13/13 same sign & |bias|>2σ).
- Cold tongue: Niño3.4 −0.69±0.10 (range −0.92…−0.58), Niño3 −0.64±0.07, 13/13. 26 °C edge 211±2 vs 224E; SST min 23.23±0.12 at 253E vs 24.29 at 268E; zonal gradient 6.03±0.18 vs 4.78; N−S asymmetry 1.32±0.04 vs 0.66 — every member. SON −1.02±0.11 worst.
- Central-equatorial trades too strong (2S-2N,190-240E): hist −0.0075±0.0010, AMIP-3 −0.0087 N/m² → atmosphere-origin, robust.
- SWnet in cold tongue: hist −17 to −19 W/m² vs CERES; AMIP only −8 to −11 → ~half of the SW deficit is coupled (cloud response to cold SST / or stratus).
- Warm pool/N-ITCZ/dbl-ITCZ Qnet deficits (−14 to −24 vs ERA5) are coupling-induced (hist−AMIP −13 to −20), from LH.
- SE Pacific: taux +0.018 N/m² too weak (alongshore winds), SWnet −9 (AMIP too) → stratocumulus deficit is atmosphere-origin.
- OAFlux-based biases ~15-25 W/m² more negative than ERA5-based everywhere (systematic reference offset).
- Ensemble coupling diagnosis unchanged: corr(SST bias, Qnet hist−AMIP) −0.68.
**Lesson:** for tropical Pacific mean-state evaluation of v3 LR, one member is enough; ensemble σ << bias.

## [2026-11-29] Analysis: ocean-side diagnosis of v3 LR equatorial Pacific cold tongue

**Data:** No tropical-Pacific ocean climo in zppy/MPAS-Analysis post → built from raw
archive/ocn/hist/*.mpaso.hist.am.timeSeriesStatsMonthly.YYYY-MM-01.nc (5.8 GB/month, uncompressed, fast reads).
Members 0101, 0051, 0321, 1985-2014; subset 15S-15N,120E-70W (72,416 of 465,044 cells), top 40 levels (~0-660 m).
Mesh: /lcrc/group/e3sm/public_html/inputdata/share/meshes/mpas/ocean/IcoswISC30E3r5.20231120.nc.
Stage 1 (ocn_climo.py, sbatch debug 1 node, 3 members in parallel × 24 procs) took ~2.5 min; outputs ~/tpflux/ocn_climo_<m>_1985-2014.nc (712 MB each, in Chrysalis HOME).
Stage 2 (ocn_eval.py, login node). Obs: WOA23 decav 1991-2020 (Ocean/WOA23; depth is NEGATIVE, lon −180..180),
Argo MLD Holte 2017 (Ocean/MLD; mld_dt_mean dims iLAT,iLON,iMONTH, lon −180..180). No velocity obs on Chrysalis;
EUC reference values were typed from memory of Johnson et al. 2002, UNVERIFIED.
**Figures (public_html):** https://web.lcrc.anl.gov/public/e3sm/jacob/v3LR-IcoswISC30E3r5_ocean-{equatorial-T-section-EUC,meridional-sections-140W-110W,maps-Z20-MLD-w50,coldtongue-seasonal-cycle}_tropPac_20261129.png
**Key results (3 members agree within a few m / 0.05 m/s):**
- East-Pacific thermocline too shallow: Z20 (130-95W) 42-45 m vs WOA 60 m; at 250E 33-37 vs 51 m. West nearly right (150E 171-174 vs 174). Tilt 121-125 vs 110 m → too steep, consistent with too-strong trades (Bjerknes).
- Cold bias is largest AT the eastern thermocline (30-125 m, 240-270E: −2.2 to −2.7 °C; T(50 m) at 265E 16.1 vs 19.1 °C). Surface bias −1.3 to −1.5. Matches Li & Xie 2015: too-strong ocean dynamic cooling from a too-shallow thermocline.
- Thermocline too SHARP everywhere (max dT/dz 0.155-0.177 vs 0.116-0.150 °C/m) and a basin-wide subthermocline cold bias (−2.2 to −2.4 °C at 200-300 m, even at 165-180E) → background-stratification / water-mass problem not set by local winds (hypothesis: ventilation/STC source waters or vertical diffusivity).
- MLD too shallow everywhere: cold tongue 24 vs 33 m, warm pool 23 vs 40, 5-10S 38 vs 68 (caveat: 10 m top layer; definition near but not identical to Argo). Consistent with weak near-surface mixing (Wu et al. 2026 SPEAR mechanism).
- EUC: OK west of 190E (0.60 m/s @157 m), weaker and shallower in the east (0.75 m/s @85 m at 235E vs ~1.0 m/s @110 m recalled) — partly method (1S-1N average).
- w(50 m) ≈ 1 m/day on the equator 180-260E; no reliable obs comparison.
- Seasonal: coldest Sep (21.4-21.9 °C) coincides with shallowest Z20 (37-45 m) and weakest EUC, NOT peak upwelling (June) → thermocline depth, not upwelling strength, sets the SON cold extreme. Seasonal obs comparison not yet done (WOA23 JAS/JFM files exist).
- TIWs not diagnosable from monthly means; highFrequencyOutput stream exists (contents unchecked).

## [2026-11-29] Analysis: tracing the equatorial subthermocline cold bias (v3 LR hist_0101)

**Data:** full-depth (to ~1500 m) T/S/σ0 climos from raw MPAS-O monthly files, 40S-40N, 120E-70W, for 1985-2014 and 1850-1859
(ocn_climo_deep.py via sbatch debug, ~2.5 min). Intermediates now in GROUP space /lcrc/group/e3sm/jacob/tpflux/ (moved earlier
1985-2014 upper-ocean climos there too). Obs WOA23 T/S → σ0 via gsw (TEOS-10; gsw 3.6.23 in E3SM-Unified). Model native potentialDensity
agrees with gsw σ0 to +0.007 kg/m³. hist_0101 RUN_REFCASE=v3.LR.piControl, RUN_REFDATE=0101-01-01.
**Script:** ocn_trace.py; summary ocn_trace_summary.md (Chrysalis ~/tpflux + laptop ~/e3sm_analysis/tp_flux_v3LR).
**Figures:** https://web.lcrc.anl.gov/public/e3sm/jacob/v3LR-IcoswISC30E3r5_ocean-{subthermocline-isopycnal-trace,isopycnal-maps-25p5-26p3,equatorial-drift-profiles}_Pacific_20261129.png
**Key results:**
- Equatorial (2S-2N,160E-90W) depth-space cold bias is mostly HEAVE (isopycnals too shallow), not water-mass change:
  50-150 m 100% heave (spice slightly WARM +0.2); 200-300 m ~75% heave (−1.7 to −1.9) + ~25% spice (−0.55).
- Density structure: σ0 ≤ 26.6 too shallow (26.3: −50 m, 26.6: −120 m) but σ0 26.9/27.1 too DEEP (+105 m) → the σ0 26.6–26.9 layer is
  ~366 m thick vs 138 m observed (basin-wide, ~38S–20N) → excess low-stratification "13 °C / mode-water" density class.
  Explains cold at 150–300 m AND warm bias at 400–700 m (+0.6 to +0.75 °C).
- Spice: cold/fresh on σ0 26.0–26.9 at equator (−0.3 to −0.6 °C, −0.07 to −0.13 psu), strongest 15–5S (−0.9 °C on 26.3) and
  connected to S. subtropics; N. subtropics are WARM/SALTY on the same isopycnals (+0.7 °C on 26.3) → cold/fresh signal is
  Southern-Hemisphere sourced (South Pacific STC / SAMW-AAIW pathway). Upper-thermocline (σ0<25.5) equatorial spice is warm/salty.
- Inherited from piControl: equatorial 150–300 m bias already −1.8 to −2.3 °C in 1850-1859; spice on isopycnals identical
  (26.3: −0.48 vs −0.50). Only 50-100 m changed (historical warming). → set during spin-up, not by historical forcing.
**Caveats:** single member; box stops at 40S so SAMW/AAIW formation regions (45–60S) not examined; annual means; WOA23 1991-2020.
**Next:** extend to 70S (SAMW formation: winter MLD, outcrop densities, Southern Ocean winds) and check piControl drift of the 26.6–26.9
layer thickness; check vertical-mixing namelist (background diffusivity, KPP) in components/mpas-ocean.

## [2026-11-29] Session summary web page
- https://web.lcrc.anl.gov/public/e3sm/jacob/v3LR_tropPac_flux_coldtongue_20261129.html
  (/lcrc/group/e3sm/public_html/jacob/, 0644; source copy ~/e3sm_analysis/tp_flux_v3LR/). Embeds all 15 v3LR-*.png figures by relative path; covers the literature, flux code options, flux/SST/ensemble/ocean/trace/mixing results, causal chain, next steps.

## [2026-11-29] Does Golaz et al. 2026 (E3SMv3 Part 2, JAMES, doi 10.1029/2025MS005302) discuss the cold tongue?
- Local PDF: ~/Zotero/storage/E4EQIY7C/ (Zotero item MEPX6YE4). Also on OSTI: https://www.osti.gov/servlets/purl/3739857 (Wiley + ESSOAr block curl with Cloudflare 403).
- Text: NO discussion of the equatorial Pacific cold tongue, thermocline, or subsurface bias. The SST-bias discussion (Fig. 7, piControl vs HadISST 1870-1900) lists three biases: N. Atlantic subpolar cold/fresh, Southern Ocean warm, and coastal upwelling warm (Namibia, W. N. America). Fig. 25 (1985-2014) text focuses on NH mid-latitude warming that reduces the N. Atlantic/Pacific cold bias.
- Figures DO show it: weak equatorial cold band (about −0.1 to −1 °C) in central-east Pacific in Fig. 7b/c and Fig. 25c, unchanged between piControl years 1-50 and 451-500 (consistent with "inherited from spin-up").
- Related statements: excessive N-Pacific ITCZ precipitation more pronounced in v3 (matches our broad N-ITCZ); double ITCZ further reduced vs v2; slight degradation of near-surface and upper-level winds vs v2; surface wind stress was a tuning metric; ocean physics unchanged from v2.1. The ocean description lists background vertical VISCOSITY 1e-4 and shear-instability interior mixing, but no background diffusivity or tidal mixing (consistent with mpaso_in).
- Draft Confluence page (CM space, page 4787634213) had "FIXME LUKE OR ALICE: do you want to add a short commentary on these SST biases?"
- Possibly relevant companions: Lin et al. 2026 (v3 LE, ESSOAr 10.22541/essoar.15012151/v1; ENSO/tropical variability), Zhang et al. 2026 (v3 spin-up, ESSOAr), Xie et al. 2025 (EAMv3: wind stress degradation).

## [2026-11-29] Does Smith et al. 2025 (E3SMv2.1, GMD 18:1613, doi 10.5194/gmd-18-1613-2025) discuss the cold tongue?
- Not in user's Zotero; open-access PDF from gmd.copernicus.org downloaded fine with curl.
- Paper is about adding FK11 MLE (submesoscale) parameterization (v2→v2.1); analysis focuses on the North Atlantic/Arctic/Nordic Seas and AMOC, plus extratropical modes and sea ice.
- NO discussion of the equatorial Pacific cold tongue, thermocline, ENSO, or tropical mixed layers. Only tropical mention: persistent salty SSS bias in the deep tropical North Atlantic and Indian Ocean.
- Relevant statements: FK11 shoals MLD ~20 m (North Atlantic); "MLD is underestimated in comparison to observations in most regions, it does not appear to lead to any widespread degradation in the climate." Global MLD RMSE ~unchanged v2→v2.1.
- Fig. A1 (global SST bias, v2 and v2.1 vs obs, 1980-2014) shows a weak equatorial Pacific cold band in both; Fig. A1c shows mostly small/insignificant change there. Fig. A3 (MLD) shows tropics slightly shallow (light blue) in v2.1, with change toward shallower MLD in the tropics.
- Implication: the v3 shallow tropical MLD (our −9 to −30 m) is consistent with "MLD underestimated in most regions" here; FK11 may contribute to tropical MLD shoaling but this paper did not examine the tropics. The cold tongue predates v2.1 (visible in v2).

## [2026-11-29] v3 spin-up preprint — [2026-11-30] user RETRACTED the 'high-res' correction: IcoswISC30E3r5 is the LR mesh; the spin-up case IS v3 LR and relevant (Zhang et al. 2026, ESSOAr 10.22541/essoar.15002110/v1 and .15002235/v1)
- Manuscript text NOT obtained: not in Zotero, ESSOAr returns Cloudflare 403 to curl, not on OSTI; paper_submission tarball on LCRC has only analysis material.
- Zenodo 10.5281/zenodo.23174659 (figures + analysis scripts + data) downloaded to /tmp/spinup. Also on LCRC: /lcrc/group/e3sm/public_html/diagnostic_output/ac.szhang/v3spinup_paper/{figures,data,paper_revision}.
- Figures cover global OHC by layer, ENSO (Niño3.4 spectra), AMOC, N. Atlantic convection, FW fluxes, SST/SSS maps (FC-FOSI − FC), e3sm_diags RMSE drift. No tropical-Pacific thermocline/cold-tongue figure.
- RELEVANT: ohc_2d/ohc_zonal_compare_0201-0250.pdf panel (a) "FC: 0201-0250 − 0001-0010" zonally integrated OHC: warming at ~300-900 m peaking near 40°S and spreading to 20°N, thin cooling in the upper ~300 m from ~40°S to 20°N, cooling at 1-2 km in 30°S-20°N. Matches our hist_0101 picture (upper thermocline isopycnals too shallow/cold, 400-700 m too warm, Southern-Hemisphere source) → the bias develops in the first ~200 yr of spin-up. (Figure reading only; IC of the spin-up not verified.)
- OHC 0-700 m rises ~5e23 J over the first ~500 yr then stabilises; deep (>2000 m) cools steadily (−0.52e22 J/decade).
- Spin-up data (readable by jacob): /lcrc/group/e3sm/ac.szhang/acme_scratch/e3sm_project/E3SMv3_testings/20231209.v3.LR.piControl-spinup.chrysalis/post/time_series/ocn_2d/*_ANN_YYYY01_YYYY12_climo.nc (0.5°, 64 levels, T/S/N², decadal, years 1-250; 25 ANN files) → can quantify σ0 26.6-26.9 layer growth directly.
- [2026-11-29] Summary page updated with Sect. 11 'Relation to published E3SM papers' (Golaz 2026, Smith 2025 only; Zhang spin-up excluded per user).
- [2026-11-30] Verified 20231209.v3.LR.piControl-spinup.chrysalis: IcoswISC30E3r5 (465044 cells, 64 lev), dt 30 min, bkg diff 0, FK11 on; IC = mpaso.IcoswISC30E3r5.rstFromG-chrysalis.20231121.nc (WOA23-initialized per Golaz 2026 Sect. 3). ocn_2d decadal ANN 0.5° climos years 1-250 only. Link to v3.LR.piControl not verifiable on disk (case_scripts only in zstash 0000fd.tar); Golaz 2026 says piControl continued from the 2000-yr spin-up.

## [2026-11-30] Analysis: how the σ0 26.6–26.9 layer and equatorial cold bias develop in the v3 LR spin-up (years 1–250)
**Data:** 20231209.v3.LR.piControl-spinup.chrysalis post/time_series/ocn_2d decadal ANN (0.5°), vs WOA23 (gsw σ0). Script spinup_layer_evolution.py (~3 min on login node); summary spinup_layer_summary.md.
**Figures:** https://web.lcrc.anl.gov/public/e3sm/jacob/v3LR-spinup_ocean-{layer2669-coldbias-timeseries,layer2669-maps-first-last-decade}_20261130.png
**Key results:**
- Two phases at the equator (2S-2N,160E-90W):
  1. FAST (0–50 yr): upper isopycnals shoal (σ0 26.6: 271 m in decade 1 → ~200 m by yr 50, obs 322; 26.3: 177→158, obs 202) → equatorial θ bias at 100–300 m reaches −2 to −3.2 °C by yr ~50 and then plateaus. Already −0.5 to −1.2 °C in the first decade. Wind/dynamics-driven heave.
  2. SLOW (50–250+ yr): σ0 26.9 deepens 437→560 m (obs 456) → layer thickens 234→349 m (obs 134); 500 m bias goes −0.7 (yr 45) → +0.1 (yr 250). Still drifting slowly at yr 250. hist_0101 values (z26.6 199, z26.9 565, 500 m +0.5 to +0.75) fit continued drift over the remaining spin-up.
- Geography (maps, last decade − WOA23 and change from decade 1): huge thickening in the eastern South Pacific (250–290E, 20–55S, off Chile) and across the tropical/N. Pacific to ~20N; THINNING in the Indian Ocean subtropics/SAMW sector (20–45S) and south of Australia. Zonal-mean Pacific lat–time: thickening first at 40–60S (yrs 10–50), then the 20S–20N band fills from yr ~30 on.
- SO 55–40S all-longitude layer is NOT too thick (165–200 vs 217); SE Pacific sector is (280–370 vs 221).
- ANN outcrop of 26.6–26.9 sits at ~59°S in the model vs ~50°S in WOA23 from decade 1 → SO surface water too light (consistent with the SO warm SST bias in Golaz 2026).
- Hypothesis (not tested): too-light SE Pacific SAMW (should be ~26.9–27.0) lands in the 26.6–26.9 class, ventilates the S. Pacific subtropical gyre/STC and thickens the tropical-Pacific layer over centuries, while Indian-sector lighter SAMW weakens. Equatorial upper cold bias forms faster than that pathway (wind-driven).
**Caveats:** WOA23 present-day vs PI forcing (upper ocean ~0.3–0.5 °C offset, small vs biases); IC = WOA23 so decade 1 already includes ~5 yr adjustment; ANN not winter; only years 1–250 of 2000; differences of ~1 °C at 200 m between this 0.5° remap and the native-mesh hist analysis (gridding/region).
- [2026-12-01] Summary page: added Sect. 9 'How the bias develops during the v3 LR spin-up' (Figs 16-17), renumbered 10-13, updated bottom line/causal chain/caveats/next steps/provenance.
- [2026-12-01] Summary page Next steps replaced with prioritized list (1 SE-Pac mode water, 2 wind test/JRA FOSI, 3 EUC + 0.5° vs native check; 4 GMPAS-IAF runs; 5 Lin LE preprint, 6 TAO; dropped list). Backup /tmp/tpflux/*.bak2.
