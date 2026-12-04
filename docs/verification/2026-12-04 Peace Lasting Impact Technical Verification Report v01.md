# 2026-12-04 Peace Lasting Impact Technical Verification Report v01

Last updated: 2026-12-04

> **DRAFT, UNDER EXPERT REVIEW.** This independent verification (v01, 4 December 2026) was carried out with an AI assistant (Claude, Anthropic) and has not yet been reviewed by a human specialist. Dr. Joseph Hughes is the first reviewer. Findings may change after review.

## Executive summary

*Companion documents: [What Has Been Checked](./2026-12-04%20Peace%20Lasting%20Impact%20What%20Has%20Been%20Checked%20v01.md) (plain-language summary) and [Further Verification Steps](./2026-12-04%20Peace%20Lasting%20Impact%20Further%20Verification%20Steps%20v01.md).*

**Verdict: Peace Lasting Impact v01 is mostly order-of-magnitude (ROM) sound, but not entirely.** It is fit for teaching once five specific problems are fixed or labelled. It is not yet fit for funders or partners to use quantitatively. The code does what its documentation says, the core physics and chemistry inputs match the published record, and no cited source is fabricated.

**Scorecard (18 outputs and inputs tested against published evidence):**

| Verdict | Count | Items |
| --- | --- | --- |
| PASS | 6 | Crater size; high-order and low-order residue fractions; K\_oc for TNT and RDX; retardation and leaching velocity; metal enrichment in crater soil |
| CONDITIONAL | 9 | Recharge rate; RDX arrival time; single-crater RDX in groundwater (5.5× high); topsoil TNT hotspots; TNT decay; chunk dissolution; plastic and casing inventory; landscape footprint; crater slumping |
| FAIL | 2 | Blow-in-place treated as low-order (300× or more too much residue); landscape groundwater RDX (24× above the highest field value found) |
| NOT TESTABLE | 1 | Microbiome, vegetation and dust plume indices |

**The five findings that matter most:**

1. **Blow-in-place (BIP) is lumped with low-order detonation at 8% residue.** Measured BIP residues are 0.000003% to 0.027% (Walsh et al. 2011). Since BIP is the normal demining method, this misstates the chemical legacy of clearance by several orders of magnitude.
2. **Groundwater RDX is not mass-balanced.** One low-order TM-62M in sandy soil peaks at 2,050 µg/L, and the landscape view reaches 8,780 µg/L. The worst plume at Camp Edwards, after years of demolition, peaked at 370 µg/L. The dilution volume is an unsourced constant.
3. **The charts and the ROM calculator overstate certainty.** The "confidence bands" are fixed-width decoration, the concentration axis is labelled in percent but plots a log index, and the calculator's green "Matches literature" badges appear for any input.
4. **Citation errors.** Clausen et al. (2004) is in *Environmental Pollution*, not *Environmental Practice*. Kinney & Graham is an airblast text cited for craters. "Taylor et al. 2004" is probably the wrong paper for dissolution rates. Hupy & Schaetzl (2008) found crater soils *less* acidic than undisturbed soils over 88 years, while the site says "acidification for >100 years".
5. **Documentation and code disagree on worked numbers.** Examples: RDX arrival in sandy soil is "\~2–3 yrs" in the docs but 4.3 yr in the code, and the soil mass for metal mixing is 3,000–6,000 kg in the docs but 7,500–13,600 kg in the code.

**Recommended bounds** for each major variable are in §4, ready to replace single values on the site.

**Fixes are not included, by request.** Corrections will be prepared separately and reviewed before release.

## 1. Scope and method

This review covers Peace Lasting Impact v01 as published in the public repository github.com/aengineerdu/peace-lasting-impact-v01 at commit 83ee9e6 (4 December 2026). The files reviewed are index.html (the simulation, about 2,150 lines of JavaScript), methodology.html, verification.html, credits.html, README.md and research-knowns-and-unknowns.md. The live site could not be opened from the review environment, so the repository files are treated as the site.

**What the model is.** A closed-form, semi-empirical model of a single landmine detonation (and a multi-blast landscape built from it), evaluated at any year from 0 to 30. It has no time-stepping and no cell-to-cell transport. Outputs are crater geometry, deposited TNT and RDX residue, sorption and leaching depth, an RDX groundwater concentration, persistent metals and plastic, a dust plume length, and microbiome and vegetation indices. There are 3 munition profiles (TM-62M, PMN-2, custom 0.05 to 25 kg) and 5 soil and biome presets.

**Framework.** The review follows the vocabulary of ASME V&V 10-2019 and the risk-informed credibility idea of ASME V&V 40-2018, adapted to an educational model:

1. **Code verification:** does the JavaScript compute what methodology.html says it computes?
2. **Independent recomputation:** the physics functions were extracted from index.html and run headless in Node.js (v22) across 5 biomes × 3 munitions × 2 detonation modes at default rainfall and wind, plus rainfall, charge-mass and landscape-density sweeps.
3. **ROM validation:** each major output was compared with published measurements or standard references. The test is order of magnitude, as the site author specified: an output passes if it falls within a factor of about 3 of the cited or measured range (half an order of magnitude) and fails if it is off by 10× or more. Between those it is conditional.
4. **Citation audit:** each reference was checked for existence, correct bibliographic details, whether it supports the specific claim attached to it, and currency.
5. **Presentation audit:** whether charts, labels and the site's own verification page represent the model honestly.

**Labels used.** PASS = within ROM of the evidence. CONDITIONAL = within ROM only under stated conditions, or evidence is thin. FAIL = off by an order of magnitude or more, or conceptually wrong. NOT TESTABLE = no quantitative evidence exists to test against (illustrative index).

Units follow the site: SI (m, kg, mg/kg, µg/L, mm/yr), with US customary added where it aids the reader.

## 2. Code-to-documentation audit

The core equations in index.html (computeScenarioState, lines 177 to 303 of the extracted script) match methodology.html Equations 1a to 5b term for term. The mismatches are in the numbers the documentation quotes as worked examples, in constants that are coded but not documented, and in the verification page's calculator.

| Item | Documentation says | Code does | Severity |
| --- | --- | --- | --- |
| Crater, residue, sorption, retardation, leaching, decay, metals, ecology equations (Eq. 1a to 5b) | As written | Same | Match |
| Retardation table (methodology §3.2) | R\_TNT / R\_RDX = 44.0/8.2 (chernozem), 10.3/2.6 (sandy), etc. | Same to 0.1 | Match |
| RDX arrival at water table, sandy soil, TM-62M, 780 mm/yr | verification.html: "\~2–3 yrs"; research doc: "1–4 years" | 4.3 yr (PMN-2: 5.0 yr) | Minor: docs understate by \~1.5× |
| Soil mass mixed with residue and metals, TM-62M | verification.html: "\~3,000–6,000 kg", giving +21 mg/kg metals | 7,500 to 13,600 kg by biome, giving 7 to 13 mg/kg | Minor: docs overstate enrichment \~2× |
| Crater volume used in landscape example | "1.8 m³" per blast | 1.36 to 2.24 m³ by biome | Match within ROM |
| Groundwater dilution volume V\_dil | "parameterized mixing volume" | max(8,000, 12,000 + t·Rain·18·K\_sat) L; no physical basis given | Undocumented constant |
| Many shape constants (0.65, 0.62, 0.38, 0.72, 1.1, 0.44, slump 0.18/0.26, dust and spread factors) | Mostly shown in equations | Present | Undocumented provenance: no source for any of them |
| Regional RDX in landscape mode | Not described | Single-crater concentration × a density boost of up to 4.5× | Undocumented, and not mass-conserving (see §4) |
| Uncertainty bands on charts | "confidence bands reflecting empirical uncertainty" | Fixed-width ribbons (±0.03 to ±0.12 of full scale, widening linearly with time), unrelated to any data | Misrepresentation (see §6) |
| Chart y-axis | Labelled 0%, 50%, 100% | Plots log-normalized concentration indices (log10(1+C)/3.2) for TNT, RDX and metals | Mislabelled axis |
| ROM calculator (verification.html) | "Interactive ROM sanity-check" | Re-runs the same equations with burial factor fixed at 1.08 (TM-62M) for every charge, and shows fixed green "Matches CRREL" and "Consistent with EPA" badges regardless of input | Self-certifying; not an independent check |

**Mass balance.** The TNT + ADNT expression never exceeds the deposited TNT mass: the maximum ratio found across all biomes, rainfall 100 to 1,600 mm/yr and years 0 to 30 was 0.89. Metals are conserved to within the coded 7% "dispersion" loss. RDX in groundwater is not mass-balanced against what left the surface, because the groundwater term uses its own 0.38 factor and a fixed dilution volume.

**Unit consistency.** ρ\_b in g/cm³ times K\_d in mL/g (L/kg) gives a dimensionless retardation term, as required. Concentrations (g → mg, kg soil) and µg/L conversions are correct. No unit errors were found.

## 3. Independent recomputation and sensitivity sweeps

Running the model outside the browser reproduces the documented behaviour and shows that the TM-62M results span roughly 4 orders of magnitude between detonation modes but less than one order between biomes. The 30-case sweep (5 biomes × 3 munitions × 2 modes) at each biome's default rainfall and wind is summarized below for the TM-62M (7.5 kg, 16.5 lb). PMN-2 results scale down as expected: crater diameter 0.48 to 0.61 m (1.6 to 2.0 ft), low-order TNT+ADNT 1.2 to 1.8 mg/kg at year 0.

| Biome (rain, mm/yr) | Crater D × H, m | TNT+ADNT yr 0 / yr 30, mg/kg (low-order) | Surface RDX yr 0, mg/kg (low-order) | RDX reaches water table | Peak RDX in groundwater, µg/L (low-order / high-order) | Metals added, mg/kg | Vegetation yr 5 / yr 30, % (low-order) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Chernozem (580) | 2.39 × 0.72 | 21.8 / 0.95 | 41 | No (>30 yr; front moves 0.029 m/yr) | — / — | 11.8 | 41 / 89 |
| Sandy (780) | 2.79 × 0.59 | 12.9 / 2.28 | 24 | Yes, 4.3 yr | 2,050 / 0.46 | 7.0 | 28 / 82 |
| Wetland (1,150) | 3.00 × 0.68 | 16.4 / 0.25 | 31 | Yes, 5.7 yr | 225 / 0.05 | 8.9 | 54 / 94 |
| Semi-arid (240) | 2.41 × 0.63 | 18.0 / 11.2 | 34 | No (>30 yr) | — / — | 9.7 | 17 / 59 |
| Forest (860) | 2.38 × 0.77 | 23.3 / 0.77 | 44 | No (>30 yr) | — / — | 12.6 | 49 / 90 |

High-order TNT+ADNT at year 0 is 0.003 to 0.005 mg/kg in every biome, about 4,400× below low-order, which is the intended CRREL contrast.

**Sensitivities found.**

- **Rainfall drives groundwater timing strongly.** In sandy soil the RDX arrival time is 13.3 yr at 300 mm/yr, 7.4 yr at 500, 4.3 yr at 780, 3.1 yr at 1,000 and 1.7 yr at 1,500 mm/yr: roughly inverse with rainfall, as the linear recharge assumption implies.
- **Crater size scales exactly as W^(1/3).** Over 0.05 to 25 kg the scaled diameter D/W^(1/3) is constant at 1.32 m/kg^(1/3) in sandy soil. Field and centrifuge data suggest a slightly lower exponent (about 0.28 to 0.30), so the model overstates the largest charges by about 10 to 15%, which is well within ROM.
- **Semi-arid TNT rises between years 0 and 5** (18.0 to 22.9 mg/kg) before falling. This is a model artifact: solid chunks are weighted at 0.65 at year 0 and dissolved TNT at 1.0 afterward, while decay in dry soil is slow. It is mass-conservative but not physical, and it shows on the chart as a hump.
- **Landscape groundwater stacking.** With 500 low-order-capable blasts in 1 km² (0.39 mi²) of sandy soil, regional RDX reaches 8,780 µg/L at year 5. The regional value multiplies a single-crater concentration rather than summing mass into an aquifer volume, so it grows without a physical ceiling short of RDX solubility (59.7 mg/L, or 59,700 µg/L).
- **Default landscape (80 TM-62M blasts, 4 km², chernozem)** gives 1.0 to 1.3% of land impacted, 7.6 kg total Pb+Cu+Zn and 99% regional microbiome. These are internally consistent with the per-blast values.

The recomputation scripts and the full 30-case table are available on request.

## 4. ROM scorecard and bounds

The site is not entirely ROM-valid, but most of it is. Of 18 outputs and inputs tested, 6 PASS, 9 are CONDITIONAL, 2 FAIL and 1 is NOT TESTABLE because no measurements exist for it. Both failures concern energetic residue reaching groundwater or soil at the wrong scale, and both are fixable.

*(The scorecard chart will be added in a later version. The table below gives every verdict.)*

| # | Output or input | Model value (default TM-62M unless noted) | Evidence | Verdict | Suggested bounds to show users |
| --- | --- | --- | --- | --- | --- |
| 1 | Crater diameter and depth | D = 1.2–1.4·W^(1/3) m; TM-62M 2.4–3.0 m × 0.6–0.8 m (7.9–9.8 ft × 2.0–2.6 ft) | Buried-charge centrifuge data give D ≈ 1.8–2.6·W^(1/3) at 0.5–2.5 m burial; shallow-laid mines crater less (Hansen & Pak 2016) | PASS | TM-62M D 2–4 m, H 0.5–1.2 m; PMN-2 D 0.4–0.9 m |
| 2 | High-order residue fraction | 1.8×10⁻⁵ (0.0018%) | 7×10⁻⁸ to 1.4×10⁻⁵ for Comp B rounds (Walsh et al. 2011) | PASS (at upper edge) | 10⁻⁷ to 2×10⁻⁵ |
| 3 | Low-order residue fraction | 8% | 4.4%, 15%, 22% measured; definition caps at 25% (Walsh et al. 2011) | PASS | 1% to 25% |
| 4 | Blow-in-place (BIP) residue | Treated as low-order: 8% | BIP measured 3×10⁻⁸ to 2.7×10⁻⁴ (Walsh et al. 2011) | **FAIL** (300× to 10⁶× high) | Treat BIP as its own mode: 10⁻⁷ to 3×10⁻⁴ |
| 5 | K\_oc, TNT and RDX | 300 and 50 mL/g | TNT 300 (estimated); RDX log K\_oc 1.80 = 63 (EPA 2017 fact sheets) | PASS | TNT 200–500; RDX 40–63 |
| 6 | Retardation and leaching velocity | v = q/(θ + ρ\_b K\_d); R\_RDX 2.6–8.2 | Standard linear-sorption result; equivalent to the vadose form when ρ\_b K\_d ≫ θ | PASS | — |
| 7 | Recharge used for leaching | 0.44·K\_sat,rel·Rain: 20% of rain (chernozem) to 64% (sandy); 24% in semi-arid | Semi-arid recharge is commonly a few percent of rain (general knowledge, not a source opened here) | CONDITIONAL | Add a recharge fraction per biome; semi-arid 1–10% |
| 8 | RDX arrival at water table | Sandy 4.3 yr (1.7–13 yr over 300–1,500 mm/yr); chernozem and forest >30 yr | Consistent in direction with Camp Edwards; no direct timing benchmark opened | CONDITIONAL | Sandy 1–15 yr; high-organic soils decades |
| 9 | RDX in groundwater, single crater | Peak 2,050 µg/L (sandy, low-order) | Camp Edwards Demolition Area 1, many detonations: max 370 µg/L, now 4.3 µg/L (EPA 2009; EPA 2025) | CONDITIONAL (5.5× high) | Show as "up to hundreds of µg/L"; tie V\_dil to aquifer flux |
| 10 | RDX in groundwater, landscape | 8,780 µg/L (500 blasts in 1 km², sandy) | Same field maximum, 370 µg/L | **FAIL** (24× high) | Cap by mass balance; same range as row 9 |
| 11 | TNT+ADNT in crater topsoil | 13–23 mg/kg mean (low-order); 0.003–0.005 (high-order) | Low-order hotspots 100s to >10,000 mg/kg locally (CRREL, as cited by the site) | CONDITIONAL: area mean plausible, hotspots understated \~10× | Show mean and a hotspot range |
| 12 | TNT parent decay | Half-life \~1 yr in moist soils | EPA: biological half-life several weeks to 6 months; site's own text says days to weeks | CONDITIONAL (2× to 20× slow) | 0.05–1 yr |
| 13 | Low-order chunk dissolution | e-folding \~0.8–1.3 yr | mm particles: months; cm chunks: many years, 60–80% lost in 3 yr outdoors (Taylor et al. 2010) | CONDITIONAL (\~2× fast) | e-folding 1–5 yr by size |
| 14 | Metals added to crater soil | +7 to +13 mg/kg Pb+Cu+Zn | Ukrainian craters 1.1–1.5× background, rarely above limits (Bonchkovskyi et al. 2025) | PASS for the output; metal inventory per mine is unsourced | +5 to +50 mg/kg |
| 15 | Plastic and casing | PMN-2 310 g; TM-62M 140 g | PMN-2 plastic body plausible; TM-62M is metal-cased (11.1 kg total with fuze, bibliomines fiche) | CONDITIONAL (inventory unsourced) | Cite a munition data sheet |
| 16 | Landscape land impacted | Poisson overlap 1 − exp(−A\_raw/A\_tot) | Correct for uniform random placement; overstates coverage for belt and clustered patterns; halo radii (12–18 m minimum) unsourced | CONDITIONAL | Label halos as illustrative |
| 17 | Crater slumping over 30 yr | Depth −26%, radius +18% | Verdun craters still distinct after 88 yr (Hupy & Schaetzl 2008); farmland tillage would erase them faster, which is not modeled | CONDITIONAL | Add a "tilled" option |
| 18 | Microbiome, vegetation, dust plume indices | 0–100% indices; dust ≤ 11.5 m | No measurement maps onto these indices; Solokha et al. 2024 report 2.1× lower microbial biomass near explosion sites | NOT TESTABLE | Present as illustrative trends only |

The chart reads each verdict as a distance: the model value divided by the nearest edge of the evidence range, so 1 means inside the range. Items 7, 15 to 18 are left off the chart because their evidence is qualitative.

## 5. Citation audit

No reference on the site is fabricated. Every named work that could be traced exists, and the core sources (CRREL, EPA, Hupy & Schaetzl) are the right ones for this subject. The problems are a wrong journal, two works cited for things they do not say, one airblast text cited for craters, and several "et al., year range" citations that point to a research group rather than a paper.

| Citation as given on the site | Exists | Details correct | Supports the claim attached | Current | Note |
| --- | --- | --- | --- | --- | --- |
| Jenkins, Walsh, Hewitt et al. (2006–2011), *Identity and Distribution of Residues of Energetic Compounds at Army Live-Fire Training Ranges*, ERDC/CRREL & *Chemosphere* | Yes | Partly: the *Chemosphere* paper is Jenkins, Hewitt, Grant, Thiboutot et al. (2006); Walsh is not an author of it | Yes for high- vs low-order contrast. The numeric fractions are better sourced to Walsh et al. (2011) | Yes (still the reference data) | Replace the year range with specific papers |
| U.S. EPA (2014/2017) Technical Fact Sheets, TNT and RDX (EPA 505-F-17-009 / 008) | Yes | Yes; both dated November 2017 | Yes: TNT solubility 130 mg/L, K\_oc 300; RDX solubility 59.7 mg/L, log K\_oc 1.80; lifetime health advisory 2 µg/L for each. TNT's transformation to 2-ADNT and 4-ADNT is listed; "covalent binding to humics" is not in the fact sheet | Check: EPA Region 1 issued a change to the RDX groundwater cleanup level at Camp Edwards in December 2025, so confirm the 2 µg/L advisory is still the right comparison | Cite the 2017 versions only |
| Clausen, Robb, Curry & Korte (2004), *Environmental Practice* | Yes | **No: the journal is *Environmental Pollution* 129(1):13–21, doi 10.1016/j.envpol.2003.10.002** | Yes for RDX leaching through sandy soil to groundwater | Yes | Correct the journal |
| Hupy & Schaetzl (2006), *Soil Science* 171(11):823–836 | Yes | Yes | Partly. It introduces bombturbation and shows crater ponding and leaching. The specific "inverts subsoil onto the rim" and ">100 years" claims were not found in the text read | Yes | Soften ">100 years" |
| Hupy & Schaetzl (2008), *Geoderma* 145:37–49 | Yes | Yes | Partly. It covers 88 years, not >100. It finds crater soils are *less* acidic (by ≈0.5 pH) than undisturbed soils, with incipient acidification. The site's "acidification for >100 years" reverses the comparison | Yes | Rephrase the pH claim |
| Solokha, Pereira, Symochko et al. (2022–2025), *Sci. Total Environ.* / MDPI | Yes, as two papers: Solokha et al. 2023, *STOTEN* 902:166122; Solokha et al. 2024, *Land* 13(10):1614 | Year range and journal pairing are vague | Partly. 2023: shelled areas higher in Pb, Cu, Cd and others, but no crater MPC exceedance in the abstract. 2024: Pb, Zn, Cd above health standards and 2.1× lower microbial biomass | Yes | Cite both papers specifically; add Bonchkovskyi et al. 2025 (*STOTEN* 964:178594), which found craters only 1.1–1.5× background |
| "Pereira et al. (2022–2024)" | Not identifiable as one work | — | Cannot assess | — | Replace with a specific paper or remove |
| Pichtel (2012), *Applied and Environmental Soil Science* | Yes | Yes | Yes for half-life ranges in general (not opened in full here) | Moderately: a 2012 review | Acceptable |
| Sunahara, Lotufo, Kuperman & Hawari (2009), *Ecotoxicology of Explosives*, CRC Press | Yes | Yes | Plausibly yes for EC50 values (book not opened) | Dated but still standard | Acceptable |
| Rocheleau et al. (2006) | Probably: Rocheleau and colleagues published TNT and RDX phytotoxicity studies in the mid-2000s | Not pinned to one paper | Not checked | — | Give the full reference |
| Taylor et al. (2004), chunk dissolution rates for Composition B | A Taylor et al. 2004 paper exists, but on TNT particle sizes from 155-mm rounds | **Likely misattributed**: dissolution rates are in Lever et al. (2005) and Taylor et al. (2010, ERDC/CRREL TR-10-2) | The 2010 report supports slow, multi-year chunk dissolution | Yes | Cite Taylor et al. 2010 |
| Kinney & Graham, *Explosive Shocks in Air* (1985) | Yes | Yes | **No: an airblast text, cited as a crater-size benchmark** | Classic | Replace with a cratering reference |
| Cooper (1996), *Explosives Engineering* | Yes | Yes | Yes in general (it has a cratering chapter; not opened) | Classic | Acceptable |
| "USACE / WES shallow-burial cratering curves" | Generic | No specific report named | Cannot assess | — | Name the report (e.g., a TM 5-855-1 or WES technical report) |
| "Hopkinson–Cranz cube-root scaling" for craters | Real concept | — | Loosely: Hopkinson–Cranz is airblast scaling; crater cube-root scaling is an analogous but separate empirical law, and data show exponents nearer 0.28–0.30 | — | Say "cube-root (Hopkinson–Cranz-type) scaling" |
| Sentinel-2 / PlanetScope crater density "\~10–500 craters/km²" | No source named | — | Plausible in order of magnitude (Bonchkovskyi et al. 2025 mapped 420,615 craters in Kharkiv region) | — | Cite a source |

**Other provenance items.** research-knowns-and-unknowns.md links the simulation through a local path (file:///i:/GitHub/…), which is broken for every reader but the author. The credits correctly separate human direction from AI generation, which is good practice and should stay prominent.

## 6. Presentation and communication

The site's warnings are clear and repeated, but three features claim more certainty than the model has. For an audience that may include funders, these matter more than any single parameter.

1. **Uncertainty bands are decorative.** The shaded ribbons on the time-series charts are fixed fractions of full scale (±0.03 for metals to ±0.12 for RDX), widened linearly with time. They are described as "confidence bands reflecting empirical uncertainty", but no data or parameter range produces them. Either compute them (for example, from the bounds in §4) or relabel them as illustrative.
2. **Chart axis is mislabelled.** The chemistry chart's y-axis reads 0% to 100%, but it plots a log index, log10(1 + C)/3.2, capped at 1. A reader will take "50%" as half the initial concentration, when it actually means about 40 mg/kg.
3. **The ROM calculator certifies itself.** verification.html repeats the model's own equations and shows green badges ("Matches CRREL", "Consistent with EPA Fact Sheets", "Topsoil-Bound (Matches Literature)") that are hard-coded and appear for any input. It also fixes the burial factor at the TM-62M value. It is a useful explainer of the equations, but it is not verification and should not be labelled as such.
4. **Inspector wording overstates confidence in places.** "Known · High Confidence" cards state that bombturbation effects last ">100 years" and that blow-in-place leaves 1–25% residue. The first goes beyond the source, and the second is contradicted by Walsh et al. (2011).
5. **Good practice worth keeping.** The unverified-model banner on every page, the known / partially known / unknown framing, and the explicit list of simplifications are exactly what a reviewer looks for. They should stay as they are.

## 7. Limits of this verification

- **AI-assisted review.** This review was carried out by Claude (Anthropic) under Jim Mitchell's direction, reviewing a model generated by a different AI (Gemini, through Google Antigravity). The recomputation is mechanical and reproducible, but the literature judgments should be checked by a human specialist. Dr. Joseph Hughes is the first intended reviewer.
- **Sources read in part.** Several sources were read from abstracts or partial text (Pennington 2006 conclusions, Taylor 2010 dissolution tables, the full Ukrainian papers, Sunahara 2009, Cooper 1996). Verdicts that rest on them are marked CONDITIONAL rather than PASS or FAIL.
- **Live site not opened.** The review environment could not reach github.io, so the visual rendering (2D maps, 3D Three.js view) was not inspected. The analysis assumes the published site matches the repository at commit 83ee9e6.
- **ROM, not calibration.** A PASS here means the output is the right order of magnitude for its stated scenario. It does not mean the model predicts any real site.
- **Fixes not yet prepared.** As requested, this report lists problems only. Corrections (citation fixes, a blow-in-place mode, a mass-balanced groundwater term, honest chart bands and labels, and a recharge fraction per biome) will be prepared separately and reviewed before release.

## Sources consulted

- Walsh, M.R., Walsh, M.E., Poulin, I., Taylor, S., Douglas, T.A. (2011). Energetic residues from the detonation of common US ordnance. *Int. J. Energetic Materials and Chemical Propulsion* 10(2):169–186. [PDF](http://erwiki.net/images/2/21/Walsh-2011-Energetic-Residues-Common-US-Ordnance.pdf)
- U.S. EPA (2017). [Technical Fact Sheet – RDX, EPA 505-F-17-008](https://19january2021snapshot.epa.gov/sites/static/files/2017-10/documents/ffrro_ecfactsheet_rdx_9-15-17_508.pdf); [Technical Fact Sheet – TNT, EPA 505-F-17-009](https://19january2021snapshot.epa.gov/sites/static/files/2017-10/documents/ffrrofactsheet_contaminants_tnt_9-15-17_508.pdf)
- Clausen, J., Robb, J., Curry, D., Korte, N. (2004). A case study of contaminants on military ranges: Camp Edwards, Massachusetts, USA. *Environmental Pollution* 129:13–21. [Record](https://data.zhenzhi.com/details/1/867478319)
- U.S. EPA Region 1 (2009). [Demolition Area 1 Decision Document Addendum fact sheet](https://archive.epa.gov/region1/mmr/web/pdf/demolitionarea1addendumfactsheetjune2009.pdf); (2025). [Decision Document Addendum: Change in RDX Groundwater Cleanup Level](https://jbcc-iagwsp.org/groundwater/RDX_DD_Addendum_Final_Jan2026.pdf)
- Hupy, J.P., Schaetzl, R.J. (2006). [Introducing "bombturbation"](https://people.geo.msu.edu/schaetzl/PDFs/Bombturbation.pdf). *Soil Science* 171(11):823–836.
- Hupy, J.P., Schaetzl, R.J. (2008). [Soil development on the WWI battlefield of Verdun, France](https://people.geo.msu.edu/schaetzl/PDFs/Verdun.pdf). *Geoderma* 145:37–49.
- Solokha, M., Pereira, P., Symochko, L., et al. (2023). [Russian-Ukrainian war impacts on the environment](https://www.sciencedirect.com/science/article/abs/pii/S0048969723047472). *Sci. Total Environ.* 902:166122.
- Solokha, M., et al. (2024). [Soil degradation and contamination due to armed conflict in Ukraine](https://ideas.repec.org/a/gam/jlands/v13y2024i10p1614-d1492424.html). *Land* 13(10):1614.
- Bonchkovskyi, O., et al. (2025). [War-induced soil disturbances in north-eastern Ukraine](https://www.sciencedirect.com/science/article/abs/pii/S0048969725002281). *Sci. Total Environ.* 964:178594.
- Taylor, S., Lever, J., et al. (2010). [Dissolution rate, weathering mechanics, and friability of TNT, Comp B, Tritonal, and Octol](https://apps.dtic.mil/sti/pdfs/ADA518701.pdf). ERDC/CRREL TR-10-2.
- Hansen, J., Pak, R. (2016). [Centrifuge characterization of buried, explosive-induced soil ejecta kinematics and crater morphology](https://link.springer.com/content/pdf/10.1007/s40870-016-0067-1.pdf). *J. Dynamic Behavior of Materials* 2:306–325.
- Pennington, J.C., et al. (2006). [Distribution and fate of energetics on DoD test and training ranges](https://www.enviro.wiki/images/4/41/Pennington-2006_ERDC-TR-06-13_ESTCP-ER-1155-FR.pdf). ERDC TR-06-13.
- TM-62M data: [Wikipedia, TM-62](https://en.wikipedia.org/wiki/TM-62); [Bibliomines fiche, TM 62 M](https://bibliomines.org/wp-content/uploads/TM_62_M.pdf). PMN-2: [Wikipedia, PMN mine](https://en.wikipedia.org/wiki/PMN_mine).
- Simulation repository: [github.com/aengineerdu/peace-lasting-impact-v01](https://github.com/aengineerdu/peace-lasting-impact-v01), commit 83ee9e6.

## Best Practice Notes

- **Separate code verification from validation in the site itself.** ASME V&V 10-2019 treats "does the code solve the equations" and "do the equations match reality" as different questions. A two-column status table on verification.html (verified / validated) would make the site's claims easy for reviewers to audit.
- **Grade credibility to the decision at stake (ASME V&V 40-2018).** For teaching, ROM is enough. If funders or partners will use the outputs to prioritize demining or remediation, the groundwater and residue terms need calibration data first.
- **Keep a parameter provenance register.** Every coded constant (about 60 here) should have a source, a range, and a note saying whether it is measured, literature-derived or a tuning choice. This is standard for environmental fate models (EPA's Guidance on the Development, Evaluation, and Application of Environmental Models, 2009, general knowledge).
- **Freeze a version for review.** Tag the commit Dr. Hughes reviews (for example v0.1-review) so that his comments and this report refer to the same code.
