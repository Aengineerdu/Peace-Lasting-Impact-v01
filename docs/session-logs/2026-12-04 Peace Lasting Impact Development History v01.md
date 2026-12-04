# 2026-12-04 Peace Lasting Impact Development History v01

Last updated: 2026-12-04

> **Status of the project:** unverified proof of concept. This history describes how the simulation was built and reviewed. It does not certify any output. See the independent verification drafts in [docs/verification](./verification/README.md), which are under expert review.

## 1. Summary

Peace Lasting Impact v01 is a self-contained browser simulation of the long-term physical, chemical and biological aftermath of landmine detonations. It covers a single 24 m crater and a multi-blast landscape of up to 25 km², over 0 to 30 years. It started on 3 December 2026 as a conversation with Google Antigravity (Gemini 4 Neon), under the direction of James E. Mitchell, and reached an independent AI-assisted verification draft by 4 December 2026, about 27 hours later.

The repository holds 10 commits, all by Jim Mitchell. The work moved through five phases: research and first build, redesign around surface gradients, scale-up to many blasts, documentation for verification, and independent review.

| Phase | Dates | Commits | Outcome |
| --- | --- | --- | --- |
| 1. Research and first build | 3 Dec, 07:00 to 07:16 | `ae1373d` | Research report, 3D crater simulation |
| 2. Redesign | 3 Dec, 07:24 to 07:51 | `d971eb1`, `e864c7d`, `11c6905` | `index.html`, welcome page, 2D map, chemical spotlight, unverified warnings |
| 3. Landscape scale-up | 3 Dec, 11:18 to 13:33 | `556447a`, `3c2cf6b` | XX blasts in YY km² mode, README |
| 4. Methods and verification pages | 3 Dec, 17:48; 4 Dec, 07:20 | `a086ba5`, `83ee9e6` | `methodology.html`, `verification.html`, `credits.html`, provenance |
| 5. Independent review | 4 Dec, 09:30 to 10:08 | `ddbd03a`, `c5e03f8` | Four verification documents and a critique response |

## 2. Origin and intent

The project is framed as peace engineering. The brief was to show the long-term consequences of war events, not the blast itself: the crater, the chemicals released, and their interaction with soil, water and living systems for years afterward. The first subject was a typical Russian landmine. The stated goals were to compare impact sizes, environments, wind and water over multiple years, to separate what is known from what is unknown, and to build something that could later take other impact types and compare them.

The opening interview fixed these choices:

- **Audience:** peace engineering students and educators, plus policymakers and NGOs.
- **Format:** an interactive 3D cutaway with synchronized time-series charts. Single self-contained HTML file, no build step.
- **Munitions:** TM-62M anti-tank (about 7.5 kg), PMN-2 anti-personnel (about 0.1 kg), and a custom charge slider.
- **Known and unknown:** a written research report plus in-app confidence indicators and citations.
- **Comparison:** pluggable "Impact Profiles" and a side-by-side compare mode from the start.
- **Environments:** chernozem farmland, sandy soil, wetland, semi-arid dryland and temperate forest.
- **Time horizon:** 0 to 30 years.

## 3. Phase 1: research and first build (3 Dec, morning)

**Research.** Web searches covered munition composition (TNT, RDX, TG-40, lead azide initiators), U.S. Army CRREL residue studies, EPA fact sheets for TNT and RDX, crater scaling, bombturbation studies of Verdun, and heavy-metal data from Ukrainian soils. The findings went into `research-knowns-and-unknowns.md`, which sorts claims into well known, partially known and unknown.

**First build.** `peace-impact-sim.html` (2,157 lines) used Three.js for a 24 m by 24 m by 8 m terrain block with a cutaway. It included:

- Crater geometry from cube-root scaling, with slow slumping over 30 years.
- A high-order versus low-order residue split (about 0.0018% versus 8%).
- Linear sorption and retardation using EPA K<sub>oc</sub> values (TNT 300, RDX 50).
- TNT and its amino breakdown products bound near the surface, RDX leaching to the water table, and non-degrading metals.
- Microbiome and vegetation recovery indices, wind dust, rainfall controls.
- A `IMPACT_PROFILES` registry and a compare mode.

A headless Node check ran all 100 combinations of biome, munition, detonation mode and year. All values were finite, and the sandy soil case sent RDX to groundwater within a few years while chernozem did not.

## 4. Phase 2: redesign (3 Dec, 07:24 to 07:51)

After the file was renamed to `index.html` (`d971eb1`), the user observed that the main visualization looked constant over time. A second interview chose:

- A switchable 2D top-down contour map plus a 3D cutaway.
- A "spotlight" selector that emphasizes one chemical and re-colors the surface gradient.
- A full-screen welcome overlay.
- Visible time evolution: ghost rim of the year-0 crater, iso-contours, wind particles, and optional auto-play.

`e864c7d` rewrote the application (about 1,350 insertions and 1,000 deletions). New elements were the welcome overlay, a 2D contamination map with hover probe, a subsurface cross-section, spotlights for TNT, RDX, metals, microplastics and soil biology, and a 3D view draped with the spotlight gradient.

`11c6905` added the "unverified proof of concept" warning: a prominent notice on the welcome screen, a persistent banner at the top of the app, and a note in the research document.

## 5. Phase 3: landscape scale-up (3 Dec, 11:18 to 13:33)

The user asked whether it was too much to model XX random explosions over 1 to 6 months in YY km². It was not. `556447a` (about 800 insertions) added a Landscape mode:

- Sliders for blast count (5 to 500), area (0.25 to 25 km²), duration (1 to 6 months) and low-order share.
- Three spatial patterns: uniform random, diagonal minefield belt, clustered hotspots.
- A seeded random generator with a re-roll button, so a layout stays fixed while time, wind or rain change.
- Per-blast kernels stamped onto a 108 by 108 grid, a Poisson overlap estimate of land impacted, cumulative metals and soil displaced, and a regional aquifer RDX term.
- A benchmark of 500 blasts at about 5 ms per grid update.

`3c2cf6b` updated the README.

## 6. Phase 4: methods, verification and credits (3 to 4 Dec)

The user asked how the calculations could be verified, and for pages with a white background to distinguish them from the dark simulation. `a086ba5` added:

- **`methodology.html`:** the equations, the parameter tables, and a frank statement that v1 is a closed-form analytical model on a display grid, not a coupled cellular or PDE solver.
- **`verification.html`:** a three-tier plan (rough-order-of-magnitude hand checks, numerical benchmarks such as HYDRUS-1D and MODFLOW, field sampling), an interactive calculator, per-scenario checks and a table of literature references.

`83ee9e6` (4 Dec, 07:20) added `credits.html`, an MIT license in the author's name, and AI provenance in the README and site: human concept and direction, physics and code generated with Antigravity and Gemini 4 Neon, and Three.js v0.146.0 from a CDN.

## 7. Phase 5: independent review (4 Dec, 09:30 to 10:08)

An independent verification was run with Claude (Anthropic) against commit `83ee9e6`, and filed under `docs/verification/` (`ddbd03a`). Dr. Joseph Hughes is named as the first human reviewer. The drafts are marked as under expert review.

**Method.** Code against documentation, headless recomputation across 30 biome, munition and mode cases plus sweeps, order-of-magnitude comparison with published data (pass within about 3×, fail at 10× or more), a citation audit, and a presentation audit, following the ASME V&V 10 and V&V 40 vocabulary.

**Result.** Of 18 outputs and inputs, 6 pass, 9 are conditional, 2 fail, and 1 is not testable.

| Verdict | Items |
| --- | --- |
| Pass | Crater size; high- and low-order residue fractions; K<sub>oc</sub> for TNT and RDX; retardation and leaching velocity; metal enrichment in crater soil |
| Conditional | Recharge; RDX arrival time; single-crater groundwater RDX (5.5× high); TNT hotspots; TNT decay; chunk dissolution; plastic inventory; landscape footprint; crater slumping |
| Fail | Blow-in-place treated as low-order (300× or more too much residue); landscape groundwater RDX (24× above the highest field value found) |
| Not testable | Microbiome, vegetation and dust indices |

**The five findings that matter most:**

1. Blow-in-place demining was lumped with low-order failure at 8% residue. Measured blow-in-place residues are far lower.
2. Groundwater RDX was not mass-balanced. The dilution volume is an unsourced constant, and landscape mode multiplied a single-crater value by a density boost.
3. Charts and the calculator overstated certainty: "confidence bands" were fixed-width decoration, a log-index axis was labelled in percent, and the green "matches literature" badges appeared for any input.
4. Several citations were wrong or misapplied: a wrong journal, an airblast text cited for craters, a probably misattributed dissolution paper, and a Verdun finding about soil acidity that the site stated in reverse.
5. Worked examples in the documentation disagreed with the code, for example RDX arrival in sandy soil and the soil mass used for metal mixing.

The review also confirmed the good news: the code does what its documentation says, mass is conserved for TNT and metals, no unit errors were found, and no cited source is fabricated.

**Documents produced** (all under `docs/verification/`):

- *What Has Been Checked*: plain-language summary.
- *Technical Verification Report*: audit, recomputation, scorecard, citation table.
- *Further Verification Steps*: ordered machine, human and field steps.
- *Verification Critique Response* (`c5e03f8`): the build assistant's reply, which accepts both failures and proposes the v02 changes below.

## 8. Planned v02 changes (not yet implemented)

The critique response proposes four tiers of work. As of this history, `index.html` has not changed since the credits commit.

| Tier | Change |
| --- | --- |
| 1. Physics | Make blow-in-place its own mode; replace groundwater RDX with a mass-balanced mixing cell and sum mass across blasts; add a per-biome recharge fraction; remove the semi-arid TNT hump |
| 2. Honesty of presentation | Fix the chart axis; compute real uncertainty envelopes from literature bounds; rename the calculator "Equation Explorer & Range Check" with dynamic badges; correct overconfident inspector cards |
| 3. Citations and documentation | Fix every citation error; sync worked examples with the code; replace a broken local file link; add a parameter provenance table (measured, literature-derived, tuned) |
| 4. Regression tests | A Node script that enforces mass balance, monotonicity and range bounds before each release |

Deferred until after Dr. Hughes's review: numerical PDE benchmarks, global sensitivity analysis, redesign of the ecological curves, and tillage or infill modelling.

## 9. Lessons and process notes

- **Speed carried risk.** A working, attractive simulation existed within hours, but its first documents asserted more than the model supported. Several flaws the review found (decorative bands, self-certifying badges, the blow-in-place shortcut) were introduced during rapid building. The early decision to add an unverified banner was right and held up.
- **Interviewing worked.** The user's answers at each stage (audience, format, scope, white background for technical pages) shaped the design and avoided rework.
- **Cross-model review is useful.** One AI built the model and another audited it. The audit's mechanical parts (recomputation, mass balance) are reproducible. Its literature judgments still need a human specialist.
- **Transparency pattern.** Warnings on every page, a known/partly known/unknown framing, an explicit list of simplifications and a credits page that separates human direction from AI generation are the project's strongest credibility features and should stay.
- **Reviewer hygiene from the report:** freeze and tag the commit that is reviewed, keep a parameter provenance register of the roughly 60 constants, and re-verify after every AI edit.

## 10. Current repository contents

| File | Purpose |
| --- | --- |
| `index.html` | Interactive simulation (2D and 3D, single crater and landscape) |
| `methodology.html` | Equations, parameters, limitations |
| `verification.html` | Verification roadmap, calculator, references, links to independent review |
| `credits.html` | Credits and AI provenance |
| `research-knowns-and-unknowns.md` | Original research report |
| `docs/verification/` | Independent verification drafts and critique response |
| `README.md`, `LICENSE` | Overview and MIT license |
| `.gitignore` | Added locally on 4 Dec, not yet committed; excludes `docs/session-logs/` |

## 11. Open items

1. Tag a review commit, then send it with the technical report to Dr. Hughes.
2. Prepare v02 corrections (Section 8) and review them before release.
3. Add the regression test script.
4. Commit `.gitignore`. Keep `docs/session-logs/` out of git.
5. Delete the test entry "SKILL TEST - delete me" from the Claude Sessions DB in Notion and its local log in `docs/session-logs/`.
6. Add further impact profiles (artillery, cluster munitions, fuel strikes) and CSV export once verification stabilizes.

## Sources

- Git history of the repository, commits `ae1373d` through `c5e03f8` (3 to 4 December 2026).
- `README.md`, `research-knowns-and-unknowns.md`, and the four documents in `docs/verification/`.
- The development conversation with Google Antigravity, 3 to 4 December 2026.
