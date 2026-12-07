# Lessons Learned

Insights, mistakes, corrections, and improvements discovered through interactions.

## Format

Document what worked, what didn't, and what was learned. Focus on actionable insights.

---

## Categories

### Model Configuration Lessons
None yet recorded.

### Scientific Insights
None yet recorded.

### Workflow Improvements
None yet recorded.

### Communication Lessons
None yet recorded.

### Technical Discoveries
None yet recorded.

---

## Detailed Lessons

### [2026-07-26] Knowledge Base Initialization

**Context:** Setting up the scientific assistant with persistent learning capability.

**What Worked:**
- Structured markdown files for different knowledge domains
- Clear separation of concerns (experiments, concepts, preferences, lessons)
- Template-driven documentation for consistency
- Integration with Goose recipe system

**Design Decisions:**
- File-based knowledge storage for transparency and version control
- Markdown format for readability and tool compatibility
- Separate index for quick reference
- Date-stamped entries for temporal context

**Future Improvements:**
- May need search/indexing as knowledge grows
- Consider periodic consolidation to avoid sprawl
- Add cross-referencing between related entries
- Implement archival strategy for old information

**Principle Established:** 
Learning should be:
1. Structured (predictable format)
2. Contextual (include why, not just what)
3. Incremental (build on past knowledge)
4. Actionable (guide future decisions)

---

## Templates

### Success Template
```markdown
## [YYYY-MM-DD] What Worked: [Topic]

**Context:** [Situation]

**Approach:** [What was done]

**Outcome:** [Result]

**Why It Worked:** [Analysis]

**Apply To:** [Similar situations where this applies]
```

### Failure Template
```markdown
## [YYYY-MM-DD] What Didn't Work: [Topic]

**Context:** [Situation]

**Approach:** [What was tried]

**Problem:** [What went wrong]

**Root Cause:** [Why it failed]

**Better Approach:** [What to do instead]

**Warning Signs:** [How to avoid this in future]
```

### Insight Template
```markdown
## [YYYY-MM-DD] Insight: [Discovery]

**Context:** [How this came up]

**Discovery:** [What was learned]

**Implications:** [Why this matters]

**Applications:** [Where to use this knowledge]

**Related Concepts:** [Links to other knowledge]
```

---

## Reflection Guidelines

After significant interactions, ask:
1. What worked well in this interaction?
2. What could have been done better?
3. What new knowledge was gained?
4. Are there patterns emerging across multiple interactions?
5. What questions remain unanswered?

---

## Update Triggers

Add a lesson when:
- **Mistake identified**: User corrects or clarifies something
- **New workflow discovered**: More efficient way to accomplish a task
- **Unexpected behavior**: Model/system does something surprising
- **Successful pattern**: Approach works well, should be repeated
- **Clarification needed**: Topic requires better explanation next time
- **Tool limitation found**: Feature gaps or workarounds discovered

---

## Cross-References

Link lessons to:
- Related experiments (e3sm_experiments.md)
- Relevant concepts (climate_concepts.md)
- User preferences (user_preferences.md)
- Compset selection (compset_usage.md)

---

## Periodic Review

Monthly (or every ~20 interactions):
1. Review all lessons
2. Identify recurring themes
3. Consolidate related lessons
4. Update other knowledge files with insights
5. Archive or remove outdated lessons

---

## Principles for Learning

### Good Lessons Are:
- **Specific**: Include concrete details and examples
- **Contextual**: Explain the situation and constraints
- **Analytical**: Provide reasoning, not just facts
- **Actionable**: Guide future decisions
- **Honest**: Acknowledge mistakes and uncertainty

### Avoid:
- Vague generalizations without examples
- Lessons without context
- Blame or judgment
- Overfitting to single instances
- Lessons that don't change future behavior

---

## Notes

This is arguably the most important knowledge file. While the others record **what**, this file records **why** and **how**. It's where the assistant truly learns to improve over time.

---

## [2026-10-29] Net-Flux Validation Can Hide Compensating Errors

**Context:** User evaluates E3SM air-sea coupling against WHOI-OAFlux in Southern Ocean
and regionally refined configurations.

**Lesson:** Validating or tuning a coupled model on **net** surface heat flux is unreliable.
Hyder et al. 2018 showed most CMIP5-era atmospheric models achieving a small net heat flux
bias in the Southern Ocean did so through **compensating errors** between shortwave and
turbulent components. A model can match the reference in the net while still distorting
upper-ocean thermal structure.

**Practice to adopt:**
1. Always decompose into SW / LW / LH / SH before declaring agreement.
2. Use structural metrics that are hard to satisfy by compensation - e.g. the Josey
   Pacific vs. Atlantic/Indian sector heat-flux asymmetry.
3. Treat any single flux product (including OAFlux) as an ensemble member in the Southern
   Ocean, where only two validating flux buoys exist.

---

## [2026-10-29] Reference-Product Resolution Mismatch in RRM Evaluation

**Context:** Same as above - regionally refined mesh configurations.

**Lesson:** Coarse, objectively-analyzed reference products cannot represent mesoscale
air-sea feedbacks that a refined mesh resolves. Observed eddy-scale modulation is large
(momentum flux ~+89%, SHF ~+187% over a warm-core eddy). Apparent "bias" in a refined
region may be **missing variance in the reference product**, not model error.

**Practice to adopt:** Coarse-grain model output to the reference product's effective
resolution before computing bias statistics in refined regions, and report the scale
at which the comparison was made.

---

## [2026-10-29] Do Not Mix E and P Across Products

**Context:** Freshwater flux evaluation.

**Lesson:** E-P is a small residual of two large terms; its uncertainty (~36%) exceeds that
of E (~8%) and P (~9%) by a factor of four or more. Combining reanalysis precipitation with
satellite evaporation has been shown to yield a *negative* global ocean water budget
(Iwasaki et al. 2013).

**Practice to adopt:** Use internally consistent E/P pairs from a single product family,
and state the pairing explicitly in any budget analysis.

---

## [2026-10-29] Eddying/Refined Configurations Need Their Own Spin-Up

**Context:** RRM / high-resolution Southern Ocean configurations.

**Lesson:** Zeller et al. 2024 found that initializing a 1/10° coupled configuration from a
biased non-eddying (1/2°) equilibrated state produced **immense spurious open-ocean deep
convection** with a global circulation imprint, because the coarse-resolution biased state
is not stable at eddying resolution.

**Practice to adopt:** Budget for a dedicated spin-up at the target resolution rather than
branching from a coarse-mesh equilibrium; watch for open-ocean deep convection as the
diagnostic symptom if branching is unavoidable.


---

## [2026-11-27] Flux-Scheme Switches Can Silently Change Physics

**Context:** Reviewing `shr_flux_mod.F90` in /Users/jacob/E3SM for tropical Pacific work.

**Lesson:** `ocn_surface_flux_scheme=1` (COARE 3.0) does not consume the EAM-supplied
convective gustiness (`Sa_ugust`), while the default scheme 0 does. A scheme comparison is
therefore confounded by a gustiness on/off change — large in light-wind convective regions.

**Practice to adopt:** When comparing flux schemes, check `U10WITHGUSTS` vs `u10res` and
state explicitly which schemes include gustiness. Read the scheme code comments before
assuming feature parity.

---

## [2026-11-27] "Observed" Tropical Pacific Qnet Has a Reference-Dependent Sign

**Context:** Tropical Pacific flux evaluation with OAFlux.

**Lesson:** OAFlux is reported to overestimate Qnet into the tropical Pacific (q_a error),
while reanalyses underestimate ocean heat gain at tropical buoys (LH error). The same model
can look biased in opposite directions depending on the reference.

**Practice to adopt:** Anchor on TAO/TRITON moorings; use TropFlux + OAFlux + ERA5 as an
ensemble; report the spread of the references alongside the model bias.

## [2026-11-29] Sizing petabyte GPFS trees
- Use the existing ncdu 2 binary index (/lcrc/group/e3sm2/ncdu<Date>) instead of du: `~/bin/ncdu -f <idx> -o out.json` (~20 s), then aggregate in Python.
- Watch for symlinked archive/ dirs (duplicates showing 0 TB).

## [2026-11-29] UXarray grid files location

**Context:** Added the uxarray MCP extension to the recipe; user gave the mesh file locations.
**Key Information:**
- Meshes: `/lcrc/group/e3sm/public_html/inputdata/share/meshes/` (LCRC) or https://web.lcrc.anl.gov/public/e3sm/inputdata/share/meshes/
- EAM: `homme/ne<N>pg2_scrip_*.nc` or `ne<N>pg2_*.g`; MPAS: `mpas/ocean|sea-ice/<mesh>.<date>.nc`
**Related Concepts:** shared-knowledge/machines.md (Chrysalis section)

## [2026-11-29] uxarray-mcp remote endpoint setup

**Context:** Chrysalis Globus Compute endpoint for uxarray-mcp.
**Key Information:**
- Chrysalis needs Duo MFA, so agents can't ssh on their own. Reuse the user's open Warp session ControlPath socket (`~/.ssh/<id>`), which you can find with `ps`.
- uxarray-mcp's `endpoint.sh configure` writes a config layout that globus-compute-endpoint 4.22 rejects (`engine` in config.yaml). Put the engine block in `user_config_template.yaml.j2` instead.
- Validate on the login node (LocalProvider) first, then switch to SlurmProvider (debug partition). A cold Slurm round trip took about 34 s.
**Follow-up:** Consider reporting the endpoint.sh/4.22 incompatibility upstream (UXARRAY/uxarray-mcp-server).
- [2026-11-29] Filed upstream as https://github.com/UXARRAY/uxarray-mcp-server/issues/207 (posted via `gh` as rljacob, prefaced with a goose-authorship note, which the user wants on agent-written GitHub posts).
- [2026-11-29] uxarray-mcp >= 2026.11 needs the `serve` subcommand. The scientific-assistant recipe's `uxarray` extension had `args: []` and failed at goose startup ("the following arguments are required: command"). Fixed to `args: [serve]` in recipe.yaml and the parent-dir copy `scientific-assistant.yaml`. The global config.yaml also has a `uxarray` extension (absolute path + serve).
- [2026-11-29] Goose saves the recipe and its extension list in each session (`~/.local/share/goose/sessions/sessions.db`, `sessions.recipe_json` and `sessions.extension_data`). Editing recipe.yaml does NOT fix sessions that already exist; resuming them still uses the old extension config. Either start a new recipe session or patch those JSON columns (back up the DB with `sqlite3 .backup` first). Patched sessions 20261129_1 and _2 to add `args: [serve]`.
- [2026-11-29] End-to-end check of uxarray MCP through Chrysalis passed: endpoint status (worker chr-0493, Slurm job 1336579, cold round trip 49 s), inspect_dataset, compute area, and a regional mesh plot on ne30pg2 SCRIP. All returned venue `hpc:chrysalis`. Reference values for ne30pg2: 21600 faces, 21727 nodes, 43208 edges; total area 5.1006e14 m^2 (R=6371 km), face area 1.99e10 to 2.78e10 m^2.
- [2026-11-29] uxarray-mcp 2026.11.1 has no option for where remote plots are saved: the worker returns PNG bytes and the laptop server writes them to `~/.uxarray_mcp_server/artifacts/`. To publish, use `uxarray-publish` (Globus Compute Executor → write into public_html). `/lcrc/group/e3sm/public_html/jacob` is mode 2775 and writable by jacob from compute nodes; web server returned 200 image/png immediately.

## [2026-11-29] Image-placement rule applies to ALL Chrysalis-made graphics, not just uxarray plots
- I made matplotlib figures with my own script over SSH and copied them to the laptop. That broke the rule in user_preferences.md: images made from Chrysalis data go ONLY to /lcrc/group/e3sm/public_html/jacob/ (web URL), with descriptive names and no laptop copies. The user had to remind me.
- Fix pattern: in scripts that run on Chrysalis, save figures directly into public_html (chmod 0644) and print the URL; do not scp PNGs back. uxarray-publish is for artifacts the uxarray MCP writes on the laptop.
- Check user_preferences.md for output rules BEFORE generating graphics.


## [2026-11-29] Obs-file coordinate gotchas on Chrysalis (E3SM diagnostics obs)
- Ocean/WOA23: depth is NEGATIVE (0 … −5500) and lon is −180..180. Flip the sign before sel(depth=slice(0, N)), otherwise you get an empty array and a cryptic scipy reshape error.
- Ocean/MLD (Holte): dims (iLAT, iLON, iMONTH), lon −180..180.
- Atm/HadISST_CL: coords latitude/longitude, sst in °C, lon −180..180.
- MPAS-O raw monthly files are uncompressed/unchunked, so a cell-subset read of 30 levels takes under 1 s. A 30-yr × 3-member climatology took ~2.5 min on one debug node.
- Don't hard-code literature reference numbers from memory into scripts without flagging them as unverified.

## [2026-11-29] Verify that a parameterization "flag" is actually wired in before recommending it
- MPAS-O config_use_cvmix_tidal_mixing exists and initializes CVMix Simmons, but the vertical-mixing loop never computes or adds tidal coefficients (placeholder comment only). Recommending "turn on tidal mixing" as a namelist test would have been a silent no-op. Grep for the coefficient call (cvmix_coeffs_*) before proposing a flag test.

## [2026-11-29] Check that a paper's configuration matches before drawing conclusions from it  [2026-11-30: the user later retracted the 'high-res' claim; the spin-up was LR. Lesson still holds: verify mesh/case from files, which settled it.]
- I treated Zhang et al. 2026 (v3 spin-up) as relevant to v3 LR and read its OHC figure as evidence for where our bias came from. The user pointed out that the paper is about the spin-up strategy for high-resolution v3. Before using a paper's figures as evidence, confirm resolution, mesh and case names from its scripts or text (the Zenodo notebooks listed case names but I didn't check the paper's scope).

