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
- Catalog: ~/e3sm_v3_catalog/E3SMv3_chrysalis_catalog.{md,csv,json}; regenerate with build_catalog_md.py (+ scan_scripts/)
- 53 RAW, 2 POST-ONLY (v3.LR.piControl, hist-GHG_0101), 2 missing (hist-GHG_0151/0201); ~677 TB
- Primary locations: ac.wlin/E3SMv3 (DECK, historical 25 members, hist-xGHG-xaer, AMIP/), ac.kai.zhang/E3SMv3 (hist-aer, piClim-*), ac.qtang/E3SMv3 (RRM AMIP, LR/RRM_ensemble)
- 12 LE members (0111,0121,0131,0141,0161,0171,0181,0191,0211,0241,0271,0301) have lnd/ocn/rof only 2025–2050
- Undocumented: SSP370 ensembles (bharrop/wagman/smahajan), v3.HR.control-1950 & hist-1950 (ac.jwolfe/E3SMv3_dev)
- [2026-11-29 update] Diagnostics: /lcrc/group/e3sm/public_html/diagnostic_output (web: https://web.lcrc.anl.gov/public/e3sm/diagnostic_output/...). Curated set in diagnostics_archive/production/{v3.LR/*, v3.*RRM*.amip_0101} (34 sims). LE members only in wlin/E3SMv3/. piControl (0001-0500) and hist-GHG diags exist even though raw data is gone. PMP for all LE in ac.szhang/e3sm-pcmdi-le. No diags for amip_bonus, LR/RRM_ensemble.
