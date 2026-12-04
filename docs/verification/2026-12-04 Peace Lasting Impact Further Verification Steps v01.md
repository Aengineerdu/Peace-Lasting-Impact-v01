# 2026-12-04 Peace Lasting Impact Further Verification Steps v01

Last updated: 2026-12-04

> **DRAFT, UNDER EXPERT REVIEW.** This independent verification (v01, 4 December 2026) was carried out with an AI assistant (Claude, Anthropic) and has not yet been reviewed by a human specialist. Dr. Joseph Hughes is the first reviewer. Findings may change after review.

## Recommendation in brief

**Fix the two ROM failures and the presentation issues first, then hand a tagged version to Dr. Joseph Hughes, then run the numerical benchmarks.** Field data come last and only if the site moves from teaching to decision support. This order spends human reviewer time on a model that already passes its machine checks.

1. **Corrections (days):** blow-in-place as its own detonation mode; a mass-balanced groundwater RDX term; computed or relabelled chart bands; a corrected chart axis; an honest calculator; citation fixes. Corrections will be prepared separately and reviewed before release.
2. **Automated regression tests (days):** lock in the corrected behaviour so later AI edits cannot silently break it.
3. **Human expert review (weeks):** Dr. Hughes first, then specialists in energetics fate and soil ecology.
4. **Numerical benchmarks (weeks):** HYDRUS-1D for leaching, a simple aquifer mixing model for groundwater.
5. **Field and lab comparison (months to years):** only if outputs will inform demining or remediation priorities.

## Machine steps

These can run without specialist time, most of them by Claude or a short script, and they settle questions of internal consistency and numerical agreement.

| Step | What it settles | Tool | Effort |
| --- | --- | --- | --- |
| Regression test suite for computeScenarioState and computeLandscapeState | Every corrected output stays within its §4 bounds after future edits | Node.js test runner on the extracted model (scripts already in the project's recompute folder) | 1–2 days |
| Mass-balance assertions | TNT, RDX and metal mass in soil + groundwater + degraded never exceeds what was deposited | Same suite | Hours |
| Monotonicity and limit tests | More charge gives a larger crater; zero rain gives no leaching; high-order is always cleaner than low-order; the semi-arid TNT hump is removed | Same suite | Hours |
| Global sensitivity analysis | Which of the \~60 constants drive each output; where provenance effort should go first | Morris screening, then Sobol indices (e.g., the SALib Python package) | 2–4 days |
| Monte Carlo uncertainty bands | Replaces decorative chart bands with ranges propagated from the §4 bounds | Sampling over the bounded inputs; percentile bands per year | 2–3 days |
| Leaching benchmark | Whether the closed-form RDX front and arrival times agree with a Richards-equation solver | HYDRUS-1D (free) with matching soil, K\_oc and recharge inputs for all 5 biomes | 1–2 weeks |
| Groundwater benchmark | A defensible replacement for the dilution volume | Simple aquifer mixing-cell or analytical plume model; MODFLOW + MT3DMS only if needed | 1–2 weeks |
| Citation re-check with database lookups | Confirms DOIs and metadata automatically | A citation checker against Crossref and OpenAlex, run on a machine whose network allows those services | Hours |
| Code-to-documentation diff on every release | Catches drift between methodology.html and the code | A script that recomputes each worked example in the docs and flags mismatches | 1 day |

An independent second AI review (a different model family from both Gemini and Claude) of the corrected code is cheap and worth doing, but it complements human review and does not replace it.

## Human steps

People are needed for the judgments a machine cannot make: whether the physics is framed correctly, whether a source really applies, and whether the site is fair to its audience.

| Reviewer | What to ask them | What to give them |
| --- | --- | --- |
| Dr. Joseph Hughes (first reviewer) | Overall soundness of the fate-and-transport framing; whether the ROM labels in the [technical report](./2026-12-04%20Peace%20Lasting%20Impact%20Technical%20Verification%20Report%20v01.md) are fair; which CONDITIONAL items most need work | A tagged commit, the [technical report](./2026-12-04%20Peace%20Lasting%20Impact%20Technical%20Verification%20Report%20v01.md), and a 1-page list of specific questions |
| Energetics fate specialist (e.g., an ERDC/CRREL or SERDP/ESTCP alumnus) | Residue fractions for each detonation mode; chunk dissolution; RDX groundwater behaviour | §4 rows 2–4 and 9–13 of the [technical report](./2026-12-04%20Peace%20Lasting%20Impact%20Technical%20Verification%20Report%20v01.md) and the code for those terms |
| Soil scientist or pedologist | Bombturbation, crater slumping, tillage, recharge by biome, chernozem parameters | §4 rows 7, 8, 17 and the biome table |
| Soil ecotoxicologist | Whether the microbiome and vegetation indices should be kept, recast, or replaced with published EC50-based thresholds | §4 row 18 and the toxicity terms |
| Humanitarian demining practitioner (e.g., from a mine action organization) | Munition inventories (TM-62M, PMN-2), realism of blow-in-place and low-order rates, and how practitioners would read the site | Munition profiles and the landscape scenarios |
| Science communicator or a student test group | Whether casual viewers understand what is and is not verified | The plain-language explainer ([What Has Been Checked](./2026-12-04%20Peace%20Lasting%20Impact%20What%20Has%20Been%20Checked%20v01.md)) and the live site |

A reviewer response form with fixed questions (agree / disagree / unsure, plus comments per item) keeps reviews comparable and gives the site a citable review record.

## Field and lab steps

These are needed only if the site is to support real decisions. Each would be a partnership with a group already sampling war-affected soils.

- **Paired crater and background soil sampling** using CRREL multi-increment sampling (Taylor et al. 2011, ERDC/CRREL TR-11-15 describes the protocol), with energetics by EPA Method 8330B and metals by ICP-MS. Ukrainian teams (Solokha, Symochko, Bonchkovskyi and colleagues) already publish this kind of data and are natural partners.
- **Pore-water sampling** with suction lysimeters below a few known-age craters in sandy and chernozem soils, to test RDX arrival times.
- **Crater morphology time series** from satellite imagery (Sentinel-2, PlanetScope) to test slumping and tillage infill.
- **Soil biology** by 16S/ITS eDNA and microbial biomass at craters of known age, to give the microbiome index something to be compared against.

## Best Practice Notes

- **Write the acceptance criteria before the benchmarks.** State in advance what agreement counts as a pass (for example, within 3× for ROM, within 30% for a calibrated term), as ASME V&V 20 does for validation metrics. Criteria set after seeing results invite rationalization.
- **Keep a verification log on the site.** A dated table of each check, who or what did it, the commit tested, and the outcome gives viewers and funders a transparent credibility record.
- **Treat AI-generated constants as hypotheses.** Each of the \~60 shape constants should be marked measured, literature-derived, or tuned. Tuned values are the first place a human reviewer should look.
- **Re-verify after every AI edit.** Agentic coding tools can change physics silently while fixing layout. A regression suite run on every commit is the cheapest protection.
