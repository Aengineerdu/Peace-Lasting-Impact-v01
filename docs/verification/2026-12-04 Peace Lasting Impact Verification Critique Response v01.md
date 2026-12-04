# 2026-12-04 Peace Lasting Impact Verification Critique Response v01

Last updated: 2026-12-04

> **DRAFT, UNDER EXPERT REVIEW.** This response was written with Google Antigravity using Gemini 4 Neon (Medium)—the AI platform and model that generated the simulation's physical principles, layout, and code under James E. Mitchell's direction—in reaction to the independent verification carried out with Claude (Anthropic) on 4 December 2026 against commit `83ee9e6`. Dr. Joseph Hughes is the first human reviewer.

*Companion documents: [Verification Index](./README.md), [What Has Been Checked](./2026-12-04%20Peace%20Lasting%20Impact%20What%20Has%20Been%20Checked%20v01.md), [Technical Verification Report](./2026-12-04%20Peace%20Lasting%20Impact%20Technical%20Verification%20Report%20v01.md), and [Further Verification Steps](./2026-12-04%20Peace%20Lasting%20Impact%20Further%20Verification%20Steps%20v01.md).*

## 1. General Assessment of the Critique

Overall, the independent verification is **rigorous, fair, and constructive**. It evaluates the simulation against an appropriate standard for an exploratory, educational Rough-Order-of-Magnitude (ROM) model (within ~3× = PASS; ≥10× or conceptually wrong = FAIL) rather than imposing a site-remediation calibration standard, while remaining uncompromising on genuine physics errors and credibility issues.

### What the critique gets right

- **Both FAIL verdicts are substantive and high-impact.**
  1. **Blow-in-Place (BIP) conflated with low-order detonation:** Treating controlled demining (BIP) at 8% residue alongside failed low-order detonations overstates clearance contamination by 300× to 10⁶× relative to Walsh et al. (2011). In a peace-engineering context, that distorts what humanitarian demining actually leaves behind.
  2. **Non-mass-conserving landscape groundwater RDX:** Multiplying single-crater groundwater RDX by an arbitrary density boost (up to 4.5×) breaks mass conservation and produces peak values (8,780 µg/L) roughly 24× above the highest field plume cited at Camp Edwards (370 µg/L).
- **The presentation findings matter most for technical credibility.** Even with clear proof-of-concept banners, three UI elements currently overstate certainty:
  - Fixed-width decorative "confidence bands" described as empirical uncertainty.
  - A chemistry chart y-axis labeled `0%–100%` that actually plots a log-normalized index (`log10(1 + C) / 3.2`).
  - Hard-coded green "Matches Literature" badges in the `verification.html` calculator that appear regardless of input.
- **Headless recomputation caught subtle behavior.** Extracting and running the JavaScript physics outside the browser surfaced the non-physical Year 0–5 TNT concentration hump in semi-arid soil and quantified the drift between worked examples in the documentation and actual code outputs.
- **The citation audit is clean, actionable cleanup.** Confirming that no cited source was fabricated is reassuring, and catching the reversed pH direction from Hupy & Schaetzl (2008), the wrong journal for Clausen et al. (2004), and Kinney & Graham (an airblast text) cited for cratering prevents easily avoided bibliographic errors.

### Two caveats to keep in mind

- **Spatial-scale nuance on single-crater groundwater RDX:** Comparing an immediately sub-crater single-blast peak (2,050 µg/L) directly against Camp Edwards's downgradient monitoring-well maximum (370 µg/L) mixes two spatial scales—pore water entering the water table directly beneath a fresh low-order charge can legitimately be higher than a diluted downgradient well plume. Even so, the current `V_dil` formula is unsourced and needs a physical mixing-cell basis, and the landscape multiplier is clearly broken.
- **Keep `v02` focused before human specialist review:** Because both the build and the verification are AI-assisted, the report's recommended sequence—fix the clear physics bugs, presentation flaws, and citations first, tag a clean version for Dr. Joseph Hughes, and defer heavy numerical benchmarks until he advises on scope—is the right engineering order.

---

## 2. Proposed Changes for the Next Version (`v02`)

### Tier 1: Fix Physics Failures & Model Artifacts (`index.html`)

1. **Separate Blow-in-Place (BIP) into its own detonation mode:**
   - Replace the 2-mode toggle (`High-Order` / `Low-Order & BIP`) with 3 distinct modes:
     - **High-Order Detonation:** `~0.0018%` (range `10⁻⁷–2×10⁻⁵`)
     - **Blow-in-Place (Controlled Demining):** `~0.01%–0.02%` (range `10⁻⁷–3×10⁻⁴`, per Walsh et al. 2011)
     - **Low-Order / Partial Failure:** `8%` (range `1%–25%`)
2. **Replace groundwater RDX with a mass-balanced mixing-cell model:**
   - Tie `V_dil` to physical aquifer parameters (impacted footprint area × mixing depth × porosity + groundwater Darcy flux over time) so **total RDX (soil + degraded + groundwater) never exceeds deposited RDX mass**.
   - In **Landscape mode**, sum deposited/leached mass across blasts into the regional aquifer mixing volume rather than multiplying a single-crater concentration by an arbitrary density boost.
3. **Add a biome-specific recharge fraction (`f_recharge`):**
   - Replace the single `0.44 * K_sat_rel * Rain` rule with explicit per-biome recharge fractions (e.g., 2–8% of annual rainfall in semi-arid dryland instead of 24%).
4. **Remove the semi-arid Year 0–5 TNT hump:**
   - Align the initial solid-chunk weighting with dissolved TNT so total topsoil TNT+ADNT decreases monotonically rather than rising artificially between years 0 and 5.

### Tier 2: Fix Presentation & Honesty Issues (`index.html`, `verification.html`)

5. **Fix the chemistry chart y-axis (`index.html`):**
   - Replace the misleading `0% / 50% / 100%` labels with an explicit log-concentration scale (with clear `mg/kg` and `µg/L` tick labels).
6. **Replace decorative uncertainty bands (`index.html`):**
   - Because `computeScenarioState` is closed-form and executes in microseconds, compute real low/high sensitivity envelopes by evaluating the model at the lower and upper literature parameter bounds from §4 of the [Technical Verification Report](./2026-12-04%20Peace%20Lasting%20Impact%20Technical%20Verification%20Report%20v01.md) (residue fraction, `K_oc`, recharge, half-life). For illustrative microbiome and vegetation indices, remove fake confidence bands and label them explicitly as uncalibrated illustrative trends.
7. **Make the ROM calculator honest (`verification.html`):**
   - Rename it to **"Equation Explorer & Range Check"**, allow selection of the actual munition profile (fixing the hard-coded `1.08` burial factor), and compute every status badge dynamically against the §4 literature bounds instead of displaying hard-coded green badges.
8. **Correct overconfident Inspector cards (`index.html`):**
   - Revise "Known · High Confidence" cards that state `>100 years` of crater acidification and `1–25%` BIP residue so they match the cited literature.

### Tier 3: Citations, Documentation Sync & Provenance (`methodology.html`, `verification.html`, `research-knowns-and-unknowns.md`)

9. **Fix all bibliographic errors identified in §5 of the Technical Verification Report:**
   - `Clausen et al. (2004)` → *Environmental Pollution* 129(1):13–21 (`doi:10.1016/j.envpol.2003.10.002`).
   - `Hupy & Schaetzl (2008)` → 88-year Verdun record; correct the pH finding (crater soils were *less* acidic than undisturbed soils, with incipient acidification).
   - `Taylor et al. (2010)` (ERDC/CRREL TR-10-2) for chunk dissolution instead of `2004`.
   - Split `Jenkins et al. (2006)` and `Walsh et al. (2011)`; split `Solokha et al. (2023)` and `(2024)` and add `Bonchkovskyi et al. (2025)` (*Sci. Total Environ.* 964:178594); replace `Kinney & Graham` with a cratering reference (`Cooper 1996` / `Hansen & Pak 2016`); remove vague `Pereira et al. (2022–2024)`.
10. **Synchronize worked examples and fix broken link:**
    - Update worked-example numbers in `verification.html` and `methodology.html` to match the updated code outputs.
    - Replace the local `file:///i:/...` link in `research-knowns-and-unknowns.md` with a relative link (`index.html`).
11. **Add a Parameter Provenance table (`methodology.html`):**
    - Tag each coded constant as **Measured / EPA**, **Literature-Derived**, or **Illustrative / Tuned** so reviewers can immediately see which values are grounded versus estimated.

### Tier 4: Lightweight Automated Regression Suite

12. **Add a Node.js verification test script (e.g., `tests/verify-model.mjs`):**
    - Run automatically before releases to enforce mass-balance invariants (soil + degraded + groundwater ≤ deposited mass), monotonicity checks (zero rain → zero leaching; High-Order < BIP < Low-Order; no semi-arid TNT hump), and §4 ROM bounds so future edits cannot silently break physics.

---

## 3. Deferred Until After Dr. Hughes's Review

- Numerical PDE benchmarks (`HYDRUS-1D`, `MODFLOW + MT3DMS`).
- Global sensitivity analysis (Morris screening / Sobol indices).
- Redesign of the microbiome/vegetation ecotoxicology curves against EC50 benchmarks.
- Farmland tillage / crater infill modeling.

Deferring these avoids over-engineering before human specialist review confirms which extensions best serve the project's audience.
