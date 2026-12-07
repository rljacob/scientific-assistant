# Compset Usage Patterns

Guidelines and rationale for selecting E3SM compsets based on science questions.

## Compset Selection Framework

### By Component Focus

#### Testing ELM (Land) Only
- **I1850CNPRDCTCBCTOP**: Full carbon-nitrogen with permafrost and CTBC fire
  - Use when: Testing carbon cycle, nitrogen dynamics, permafrost processes
  - Resolution: ne4pg2_ne4pg2 (fast testing)
  
- **I1850GSWCNPRDCTCBC**: Similar with different physics
  - Use when: Comparing land physics configurations

#### Testing EAM (Atmosphere) Only
- **F1850**: Atmosphere-land coupled, prescribed ocean/ice
  - Use when: Testing atmospheric physics, aerosols, clouds
  - Resolution: ne4pg2_oQU480 (low res for testing)

#### Testing EAMxx (SCREAM)
- **F2010-SCREAMv1**: Next-gen atmosphere model
  - Use when: Working on EAMxx/SCREAM code
  - Resolution: ne4pg2_ne4pg2

#### Testing MOSART (River Routing)
- **RMOSGPCC**: River routing only
  - Use when: Testing river routing code
  - Resolution: r05_r05

#### Testing MPAS-Ocean
- **CMPASO-NYF**: Ocean-ice coupled with normal year forcing
  - Use when: Testing ocean physics
  - Resolution: T62_oQU120

#### Testing MPAS-SeaIce
- **DTESTM**: Data ocean with MPAS sea ice
  - Use when: Testing sea ice code
  - Resolution: T62_oQU240

### Multi-Component Testing

#### Two Components Modified (ELM + EAM)
- **F1850**: Atmosphere-land coupled
  - Covers both components efficiently

#### Multiple Components Modified
- **WCYCL1850NS**: Fully coupled water cycle (no stub)
  - Use when: Changes affect 2+ components beyond ELM+EAM
  - Resolution: ne4pg2_r05_oQU480
  - Warning: Slower, more complex

### By Time Period

#### Pre-industrial (1850)
- **\*1850\***: Pre-industrial CO2 and forcing
  - Use when: Long-term climate, equilibrium studies

#### Historical
- **\*HIST**: Transient historical forcing (1850-present)
  - Use when: Comparing to observations, attribution

#### Present-day (2000/2010)
- **\*2000 or \*2010**: Modern CO2 and forcing
  - Use when: Current climate, short-term validation

#### Future Scenarios
- **\*SSP\***: Shared Socioeconomic Pathways
  - Use when: Climate projections

### By Physics Options

Look for compset suffixes:
- **RDCTCBC**: Full chemistry and carbon cycle
- **ECO**: Ecosystem dynamics
- **BGC**: Biogeochemistry
- **PT**: Prescribed tracers
- **CMIP6**: CMIP6-configured physics

## Resolution Pairing Strategies

### Fast Testing
- Atmosphere/Land: ne4pg2_ne4pg2
- Ocean: oQU480 or oQU240
- River: r05

### Production/Science Runs
- Atmosphere/Land: ne30pg2 or ne120pg2
- Ocean: oEC60to30 or higher
- River: r05

### Performance Testing
- Match production resolution
- Consider node/core count constraints

## Common Patterns

### Code Development Cycle
1. **Development**: Use lowest resolution (ne4pg2)
2. **Verification**: Short run at target resolution
3. **Testing**: System tests (SMS, ERS)
4. **Production**: Full resolution, long integration

### Cross-Component Impact Assessment
1. Start with single component (stub others)
2. Add coupled components incrementally
3. Full system last

## Selection Checklist

When choosing a compset, ask:
1. Which components have code changes?
2. What time period is scientifically relevant?
3. What processes must be active (carbon, chemistry, etc.)?
4. What resolution balances science needs and computational cost?
5. Are there similar past experiments to reference?

---

## Usage History

### [2026-07-26] Initial Framework
Created compset selection guidelines based on E3SM documentation and development workflows.

---

## Notes

- Compset definitions: `cime_config/allactive/config_compsets.xml`
- Query available: `cd cime/scripts && ./query_config --compsets all`
- Machine constraints matter: Some machines may not support all compsets

---

## [2026-11-27] E3SM Ocean–Atmosphere Flux Options (driver / shr_flux_mod)

**Context:** User's checkout /Users/jacob/E3SM, master @ 20150836d1 (2026-11-20),
bp_maint3.2-4576. Surveyed in support of tropical Pacific flux evaluation.

**Code locations:**
- Flux algorithms: `share/util/shr_flux_mod.F90` (2910 lines)
  - `shr_flux_atmOcn` (L144) — schemes 0 and 1
  - `shr_flux_atmOcn_UA` (L704) — scheme 2
  - `shr_flux_atmOcn_diurnal` (L1305) — diurnal warm layer / cool skin
  - `cor30a` (L2576) — COARE 3.0 core
- Caller: `driver-mct/main/seq_flux_mct.F90` (UA called at L1170, L1650)
- Namelist definitions: `driver-mct/cime_config/namelist_definition_drv.xml`
  (`ocn_surface_flux_scheme` L893, `flux_diurnal` L880, `atm_gustiness` ~L190)
- XML: `driver-mct/cime_config/config_component_e3sm.xml` (`ATM_SUPPLIES_GUSTINESS` L228)

**`ocn_surface_flux_scheme`** (group `seq_infodata_inparm`, integer, default 0):
| Value | Algorithm | Notes |
|---|---|---|
| 0 | E3SMv1 / CESM1.2 Large-and-Pond-type | DEFAULT. Accepts atm gustiness (added in quadrature to vmag). |
| 1 | COARE 3.0 (Fairall et al. 2003) | Added 2019 (Reeves Eyre, Zhang; code from Toniazzo). 2024 wave-coupling extension (E. Thomas, LANL): optional z0wav, ustarwav, charnockSeaState from WW3. **Atm-supplied gustiness NOT implemented** (comment at L634). |
| 2 | University of Arizona (Zeng et al. 1998) | Fit to TOGA COARE + TAO data (tropical Pacific). Own convective velocity scale w*. Explicit convective gustiness removed 2019-May (Reeves Eyre). |

**Gustiness pathway:**
- `ATM_SUPPLIES_GUSTINESS`: default FALSE; **TRUE for `_EAM` compsets, FALSE for SCREAM/EAMxx**.
- EAM: ZM-precip-based gustiness in `clubb_intr.F90` (`vmag_gust` pbuf, `PREC_DP`),
  controlled by `clubb_use_sgv` (default `.true.` for phys="default" in
  `namelist_defaults_eam.xml` L2009; `.false.` generic default L874).
- Exported as `Sa_ugust`; coupler diagnostic `So_u10withgusts`, `u10res` (resolved, no gust).
- EAM history field: `U10WITHGUSTS`.
- **Trap:** switching 0 → 1 silently removes gustiness. Large effect on LH in light-wind
  convective regions (warm pool, ITCZ).

**`flux_diurnal`** (logical, default `.false.`): diurnal warm layer / cool skin in flux calc.
Most relevant in the western Pacific warm pool.

**Grids/compsets relevant to tropical Pacific work:**
- No tropical Pacific RRM alias in `cime_config/config_grids.xml` (only `1x1_tropicAtl`).
- Standard v3 coupled: `ne30pg2_IcoswISC30E3r5`; high-res `ne120pg2_r025_IcoswISC30E3r5`,
  `ne120pg2_r025_RRSwISC6to18E3r5`.
- Coupled compsets (`cime_config/allactive/config_compsets.xml`): `WCYCL1850`,
  `WCYCL1850-CMIP7`, `WCYCL1850-4xCO2`, `WCYCL1850-1pctCO2`, `WCYCL1850NS-OMEGA`,
  `BGWCYCL*`, `A_WCYCL20TR_AR5emis_superfast`, etc.

**Recommended sensitivity test pattern:** short F-compset or coupled cases varying
`ocn_surface_flux_scheme` 0/1/2 and `flux_diurnal`; compare `U10WITHGUSTS`, LHFLX, SHFLX
against TAO/TRITON moorings. Pair WCYCL with matching F compset for AMIP-vs-coupled attribution.

## [2026-11-29] MPAS-Ocean vertical/eddy mixing settings in v3 LR (IcoswISC30E3r5)

**Source:** /Users/jacob/E3SMmaint3.0 (maint-3.0 @ 041e001fb7, v3.0.2-103) + production CaseDocs/mpaso_in of
v3.LR.historical_0101 (code snapshot .../v3.LR.historical_0051/code/20240305; empty user_nl_mpaso; no SourceMods).
maint-3.0 bld defaults == production mpaso_in for all mixing keys; master identical too (except datm-forced GM κ=600, n/a coupled).
Note: bld/namelist_files/namelist_defaults_mpaso.xml OVERRIDES Registry.xml defaults (e.g., background diffusion Registry 1e-5 → bld 0.0;
GM/Redi Registry 600 → bld 900/400). Always check bld file + CaseDocs, not Registry.
**Values:**
- config_cvmix_background_diffusion = 0.0 (set by M. Petersen 2017-10-16, commit 7bfabec6e9 "Change bkd vert diff from 1e-5 to zero"); background_viscosity = 1e-4; scheme 'constant' (Bryan-Lewis available, off).
- Tidal mixing: config_use_cvmix_tidal_mixing=.false.; AND in mpas_ocn_vmix_cvmix.F the loop has only a placeholder "! put tidal mixing here"; cvmix_init_tidal('Simmons') is called if enabled but no cvmix_coeffs_tidal call exists → turning the flag on does nothing (maint-3.0 and master).
- Double diffusion off (placeholder too). Convection on (κ=1.0 m²/s when N²<0).
- KPP: Ri_crit 0.25, enhanced diff on, Langmuir NONE (MPASO_WAVE=false), BLD smoothing on; shear KPP (LMD94) Ri0=0.7, ν0=5e-3, exp 3, Prandtl 1.
- GM: closure 'constant' for IcoswISC30E3r5 (global default EdenGreatbatch), κ=900; Redi constant κ=400, surface & slope taper, max slope 0.01; horizontal 'ramp' 20–30 km on dcEdge → effective taper ~0.95–0.97 in tropics (dcEdge median 30.5 km, 62% edges full).
- Submesoscale (Fox-Kemper MLE) on, Ce=0.08, Lf_min 1 km, τ 2 d.
- SW: Jerlov type 3 (= IB: rfac 0.67, d1 1.0 m, d2 17 m). dt 30 min, split_explicit_ab2. Top layers 10 m. EOS 'jm'.
**G-compsets for ocean-ice tests (maint-3.0):** see config_compsets.xml in components/mpas-ocean/cime_config.
