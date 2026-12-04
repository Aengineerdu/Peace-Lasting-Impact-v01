# 2026-12-04 Peace Lasting Impact What Has Been Checked v01

Last updated: 2026-12-04

> **DRAFT, UNDER EXPERT REVIEW.** This independent verification (v01, 4 December 2026) was carried out with an AI assistant (Claude, Anthropic) and has not yet been reviewed by a human specialist. Dr. Joseph Hughes is the first reviewer. Findings may change after review.

## The short version

**Most of what the Peace Lasting Impact simulation shows is in the right ballpark, but a few numbers are too high and should not be quoted yet.** The simulation imagines what one landmine explosion, or hundreds of them, leaves behind in the soil and groundwater over 30 years. It was built with the help of an AI system, so in December 2026 it was put through an independent check.

"Checked" here means three things:

1. **The math was re-run outside the website** to confirm the site calculates what its own documentation says it calculates. It does.
2. **Each important number was compared with real measurements** from U.S. Army test ranges, U.S. EPA data and recent studies of war-damaged soils in Ukraine. The test was whether the simulation is in the right ballpark, meaning within about a factor of 3, not whether it is exact.
3. **Every source the site cites was looked up** to confirm it exists and says what the site claims.

The check found 6 results in the right ballpark, 9 that are roughly right but depend on conditions, 2 that are clearly too high, and 1 that cannot be checked because nobody has measured it.

*(The scorecard chart will be added in a later version. The table in §4 of the [Technical Verification Report](./2026-12-04%20Peace%20Lasting%20Impact%20Technical%20Verification%20Report%20v01.md) gives every verdict.)*

**How to read this chart.** Each dot is one thing the simulation calculates. A dot at 1× means the simulation's number falls inside the range scientists have measured. A dot at 10× means the simulation is ten times off. Grey dots in the green band are in the right ballpark; blue dots further right are the ones to treat with caution. Measured data do not exist for a few results, such as the soil-life and plant-recovery curves, so they are not shown.

## What holds up

These parts of the simulation match published science closely enough to use for learning and discussion.

| What you see | What the simulation says | Why you can trust it |
| --- | --- | --- |
| Crater size | An anti-tank mine leaves a crater about 8 to 10 ft (2.4 to 3 m) across and 2 to 3 ft (0.6 to 0.8 m) deep | Matches explosion tests in soil |
| A clean blast vs. a failed blast | A mine that explodes properly leaves almost no explosive behind; one that only partly explodes can leave a few percent to a quarter of its explosive in the soil | Matches U.S. Army range measurements |
| TNT stays put, RDX moves | TNT sticks to rich, dark soil; RDX washes down toward groundwater, especially in sand | Matches U.S. EPA data on both chemicals |
| Metals never go away | Lead, copper and zinc from the mine stay in the crater soil for the full 30 years | Metals do not break down; Ukrainian crater studies find modestly raised levels, as the simulation does |
| Sandy soil is the riskiest | Groundwater is reached in years in sandy soil, but not within 30 years in black-earth farmland or forest | Follows directly from how strongly each soil holds the chemicals |

## Treat with caution

**Two results are clearly too high. Do not quote them.**

- **Demining by controlled explosion ("blow-in-place").** The simulation treats it like a failed blast that leaves about 8% of the explosive behind. Measurements show controlled demolition usually leaves far less, typically well under a tenth of a percent. As a result the site overstates the pollution that demining itself causes.
- **RDX in groundwater across a whole landscape.** With many blasts, the simulation adds up groundwater pollution in a way that does not respect how much chemical was actually there. It can show levels more than 20 times higher than the worst ever measured at a heavily used U.S. Army demolition site (370 micrograms per liter).

**Some results are roughly right but come with conditions.**

- **RDX in groundwater under a single crater** is about 5 times higher than the worst field measurement found. The general message holds (sandy soil lets RDX reach groundwater above the EPA health advisory), but the exact number should not be quoted.
- **How fast chemicals break down or dissolve** is within a factor of 2 to 3 of measurements, which is good for this kind of model but varies a lot from place to place.
- **Pockets of high contamination** right at the crater can be 10 times higher than the averages the simulation reports.
- **Groundwater timing in very dry land** uses more rain soaking in than real dry soils allow. The conclusion, that RDX does not reach groundwater there within 30 years, still holds.
- **Crater filling over time** does not include farmers ploughing craters flat, which happens quickly on working farmland.

**Parts of the website look more certain than they are.** The shaded "confidence bands" on the charts are drawn at a fixed width and do not come from data. One chart's axis says "percent" but shows a different kind of scale. The "verification" calculator shows green "matches the literature" badges no matter what you enter.

**A few references need correcting.** One journal name is wrong, one book about blast waves in air is cited for crater sizes, and one study on old battlefield soils says almost the opposite of what the site says about soil acidity.

Corrections for all of these are under consideration for the next version.

## What nobody knows yet

Some things the simulation shows are educated guesses because the science does not exist yet. The soil-life and plant-recovery percentages fall in this group. No study has followed a modern farm crater for 30 years, and nobody knows well how explosives, metals and plastic fragments act together on soil life over decades. Treat those curves as a picture of the idea, not a prediction.

## How to read the site

- **Use it to compare, not to predict.** It is good at showing that sand is riskier than black earth, or that a failed blast is thousands of times dirtier than a clean one. It cannot tell you the pollution level at any real place.
- **Quote ranges, not single numbers.** Where you need a figure, use the ranges in the [technical report](./2026-12-04%20Peace%20Lasting%20Impact%20Technical%20Verification%20Report%20v01.md) rather than the number on screen.
- **Remember who built it.** The physics and code were generated by an AI system under human direction, and this check was carried out with a second AI system. A human specialist review is the next step.

The full technical report, [*2026-12-04 Peace Lasting Impact Technical Verification Report v01*](./2026-12-04%20Peace%20Lasting%20Impact%20Technical%20Verification%20Report%20v01.md), gives every number, source and test behind this summary.
