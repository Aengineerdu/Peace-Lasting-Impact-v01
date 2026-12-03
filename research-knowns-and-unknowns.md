# Peace Engineering: Long-Term Environmental & Biological Impacts of Landmine Detonations
## Scientific Basis: What Is Known, Partially Known, and Unknown

> [!WARNING]
> **Unverified Simulation — Proof of Concept Only:** The accompanying interactive simulation has **not** been empirically verified or calibrated against field measurements. It exists strictly for proof-of-concept demonstration and future development, and must not be used for operational, remediation, agricultural, or safety decisions.

> **Context:** This report accompanies the interactive Peace Engineering simulation ([index.html](file:///i:/GitHub/AntiGravity%20Projects%202026/Peace%20Lasting%20Impact%20v01/index.html)). Its purpose is to make transparent the physical, chemical, and biological evidence behind the simulation—explicitly separating well-established empirical science from context-dependent estimates and genuine scientific unknowns.

---

## 1. What Is Actually Used: Typical Soviet / Russian Landmines

Landmines deployed in contemporary and historical conflicts (e.g., Eastern Europe, Central Asia, Middle East, Southeast Asia) vary by more than **two orders of magnitude** in explosive mass and casing chemistry. Our v1 simulation models two canonical presets plus a continuous charge-size slider, structured as pluggable **Impact Profiles** so artillery shells, cluster munitions, or fuel-air/industrial strikes can be added later.

| Munition Preset | Category | Main Explosive Fill | Explosive Mass | Casing & Fuze Materials | Primary Chemical & Physical Legacy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **TM-62M** | Anti-Tank (Blast) | TNT, TG-40 (40% TNT / 60% RDX), or MS (RDX/TNT/Al) | ~7.5 kg | Stamped sheet steel (~2.0 kg), MVCh-62 / MVP-62 fuze (steel, aluminum, Bakelite/plastic, lead azide / tetryl booster) | Large crater (2–3.5 m dia.), heavy soil inversion (*bombturbation*), Fe/Pb/Cu/Zn/Al fragments, TNT/RDX/ADNT residues (severe if low-order/BIP) |
| **PMN-2** | Anti-Personnel (Blast) | TG-40 (RDX/TNT composite) | ~0.10 kg (100 g) | Injection-molded plastic / Bakelite body (~320 g), rubber pressure plate, steel/brass/aluminum internal fuze, lead azide initiator | Small crater (0.4–0.8 m dia.), persistent **polymer microplastics**, concentrated RDX/TNT surface pocket, Pb/Cu/Zn trace hotspot |
| **Custom Scalable Charge** | User-defined (0.05 – 25 kg TNT-eq) | Configurable TNT/RDX ratio | 0.05 – 25 kg | Scaled steel + primer/fuze mass | Allows students & policymakers to compare anti-personnel, anti-tank, and larger ordnance |

---

## 2. Scientific Confidence Matrix: Known vs. Partially Known vs. Unknown

### A. Well-Known (High Scientific Confidence)

1. **Physical Crater Scaling & "Bombturbation"**
   - **Evidence:** Hopkinson–Cranz cube-root scaling ($L = k \cdot W^{1/3}$) reliably approximates crater diameter ($D$) and depth ($H$) as a function of TNT-equivalent charge mass $W$ (kg) and soil geotechnical properties (US Army Corps of Engineers / WES). Cohesive clays yield steeper craters; dry sands yield wide, shallow craters; saturated soils couple shockwaves efficiently but experience slump/fallback.
   - **Pedogenic Disruption:** Hupy & Schaetzl (2006, 2008) established that explosive excavation (*bombturbation*) destroys soil horizons (O/A/B), inverts nutrient-poor subsoil onto the ejecta rim, compacts the crater floor, and creates a closed micro-depression that traps water and alters long-term soil pH and organic accumulation for **>100 years**.

2. **High-Order vs. Low-Order / Blow-in-Place (BIP) Detonation Residues**
   - **Evidence:** Foundational snow-range deposition studies by the U.S. Army Cold Regions Research and Engineering Laboratory (**CRREL**: Jenkins, Walsh, Hewitt et al., 2000–2011) proved a critical distinction:
     - **High-Order (complete) detonation:** Consumes >99.998% of the main charge, depositing **<0.002%** unconsumed energetic mass (milligrams to tens of milligrams) around the crater.
     - **Low-Order (partial) detonation or Blow-in-Place (BIP) clearance:** Leaves **1% to >25%** of the main charge unconsumed as solid chunks, flakes, and crystalline dust scattered across the crater and ejecta apron, producing localized hotspots of **100 to >10,000 mg/kg** that dissolve slowly over years (sometimes forming photolytic "pink water" in pooled craters).

3. **Contrasting Chemical Fate of TNT vs. RDX**
   - **Evidence:** U.S. EPA Technical Fact Sheets & SERDP/ESTCP studies establish sharp differences in environmental mobility:
     - **TNT (2,4,6-Trinitrotoluene):** Water solubility ~130 mg/L (20 °C); moderate-to-high organic carbon partitioning ($K_{oc} \approx 300\text{ mL/g}$). Rapidly transformed in biologically active soils into **2-ADNT** and **4-ADNT** (amino-dinitrotoluenes), which bind even more tightly—and often covalently—to soil humic substances, trapping toxicity in the topsoil/root zone.
     - **RDX (Hexogen):** Water solubility ~42–60 mg/L; **very low soil sorption** ($K_{oc} \approx 40\text{–}63\text{ mL/g}$, $\log K_{oc} \approx 1.6\text{–}1.8$). RDX is poorly retained by soil organic matter and resists aerobic biodegradation, making it a **major groundwater leaching hazard** that migrates vertically through the vadose zone into aquifers.

4. **Indefinite Persistence of Heavy Metals**
   - **Evidence:** Heavy metals introduced by casings, fuzes, primers, and shrapnel—principally **Lead (Pb), Copper (Cu), Zinc (Zn), Iron (Fe), Aluminum (Al)**, and trace **Cadmium (Cd) / Arsenic (As)**—do not biodegrade. Recent field sampling of craters in Ukrainian chernozem (2022–2025) confirms localized spikes exceeding Maximum Permissible Concentrations (MPCs) inside craters and ejecta zones, tightly retained in high-humus topsoils.

---

### B. Partially Known / Context-Dependent (Medium Scientific Confidence)

1. **Field Degradation Half-Lives Across Diverse Climates & Soils**
   - Laboratory half-lives are well measured, but field values vary by **1–2 orders of magnitude** depending on moisture, temperature, pH, organic carbon ($f_{oc}$), and anaerobic micro-sites:
     - TNT in active surface soil: days to several weeks (longer in arid/cold soils).
     - 2-ADNT / 4-ADNT bound residues: months to many years.
     - RDX: weeks/months in anaerobic wetlands vs. **years to decades** in well-aerated dry or sandy soils and groundwater plumes.

2. **Soil Microbiome Disruption & Adaptation**
   - High local concentrations of TNT, heavy metals, and blast heat sharply reduce microbial biomass, earthworms, and soil enzymatic activity immediately post-blast. Over months to years, resistant taxa (*Pseudomonas*, *Clostridium*, *Gordonia*, white-rot fungi) colonize and metabolize nitro-aromatics, but full restoration of pre-blast fungal/mycorrhizal diversity and nutrient cycling is slow and highly site-specific.

3. **Phytotoxicity & Crop Bioaccumulation**
   - TNT and ADNTs inhibit seed germination and stunt root elongation; RDX is readily taken up via transpiration streams into plant shoots/leaves, causing chlorosis/necrosis at high doses and raising food-chain concerns in agricultural soils. Exact crop-to-soil transfer factors vary widely by species (e.g., wheat vs. grasses vs. woody pioneers) and soil pH.

4. **Wind-Driven Dust Resuspension & Microplastic Fragmentation**
   - In dry/semi-arid environments, wind erodes fine crater rim particulates carrying sorbed TNT/ADNTs and heavy metals downwind. Plastic-cased mines (e.g., PMN-2) shatter into micro- and meso-plastics that weather slowly under UV, though quantitative field transport rates of munition-derived plastics remain sparsely measured.

---

### C. Unknown / Active Research Frontiers (Low Confidence / Open Questions)

1. **Long-Term Synergistic ("Cocktail") Ecotoxicity**
   - Most toxicology tests evaluate TNT, RDX, Pb, or Cu *individually*. How co-occurring energetic metabolites, heavy metals, PAHs/soot, and fragmented polymers interact over 10–30 years in living soil food webs (nematodes, mycorrhizae, pollinators) is largely **unknown**.

2. **Future Remobilization of "Bound" Residues**
   - TNT/ADNT covalent binding to humic acids is often treated as permanent immobilization ("natural attenuation"). Whether future climate extremes (drought-rewetting cycles, acid precipitation, deep agricultural plowing, or flooding) can release bound toxic intermediates decades later remains an **open scientific question**.

3. **Real-World Battlefield Low-Order & BIP Frequencies**
   - CRREL data derive primarily from controlled military test ranges. In active war zones—where munitions experience corrosion, water ingress, sympathetic detonation, vehicle crush, or hasty Blow-in-Place demining—the true statistical distribution of unconsumed explosive mass per crater is **poorly constrained**.

4. **Multi-Decadal Recovery of Modern Agricultural Chernozems**
   - Classic *bombturbation* recovery studies (e.g., Verdun, France) track temperate forest regeneration over ~100 years. There is not yet a 30-year empirical dataset tracking modern high-explosive craters in intensively farmed black-earth (chernozem) ecosystems.

---

## 3. How the Simulation Models These Processes (0–30 Years)

The interactive simulation uses a **transparent, parameterized first-order fate-and-transport model** coupled to 3D terrain and subsurface visualization:

- **Crater Geometry:** $D = k_d \cdot W^{1/3}$, $H = k_h \cdot W^{1/3}$, with soil-specific cohesion/saturation factors and gradual geomorphic slumping over 30 years.
- **Sorption & Retardation:** $K_d = K_{oc} \cdot f_{oc}$, yielding retardation factor $R = 1 + \frac{\rho_b}{\theta} K_d$. High $f_{oc}$ (Chernozem, Wetland, Forest) retains TNT and heavy metals in the topsoil while allowing low-$K_{oc}$ RDX to leach downward with net rainfall infiltration.
- **Wind & Water Drivers:**
  - **Rainfall / Infiltration** drives vertical leaching velocity ($v_{\text{leach}} \propto \text{Rain} / R$), groundwater plume expansion, and surface runoff/pooling inside the crater.
  - **Wind Speed & Direction** drive initial airborne blast fallout asymmetry and multi-year surface dust resuspension (strongest in Semi-Arid and Sandy environments, suppressed by moisture and vegetation cover).
- **Biological Response:**
  - **Soil Microbiome Index (0–100%):** Drops sharply from thermal/blast shock and acute TNT/metal toxicity, then recovers logistically as bioavailable energetics decay—capped below 100% where persistent heavy metals remain elevated.
  - **Vegetation & Ecological Cover (0–100%):** Tracks pioneer colonization, moisture-trapping in crater bowls, phytotoxicity suppression from root-zone TNT/RDX/Pb, and slow horizon rebuilding.
- **Uncertainty Envelopes:** Time-series charts render shaded **confidence bands** reflecting empirical uncertainty (narrower for heavy metal persistence, wider for RDX half-life and microbiome recovery).

---

## 4. Key References

1. **Jenkins, T.F., Walsh, M.E., Hewitt, A.D., et al. (2006–2011).** *Identity and Distribution of Residues of Energetic Compounds at Army Live-Fire Training Ranges.* U.S. Army ERDC / CRREL Technical Reports & *Chemosphere*.
2. **U.S. EPA (2014 / 2017).** *Technical Fact Sheet – 2,4,6-Trinitrotoluene (TNT)* and *Technical Fact Sheet – Hexahydro-1,3,5-trinitro-1,3,5-triazine (RDX).* Office of Land and Emergency Management.
3. **Hupy, J.P., & Schaetzl, R.J. (2006, 2008).** *Introducing "Bombturbation," a Singular Type of Soil Disturbance and Mixing*, *Soil Science*; and *Soil Development on the WWI Battlefield of Verdun, France*, *Geoderma*.
4. **Pichtel, J. (2012).** *Distribution and Fate of Military Explosives and Propellants in Soil: A Review.* *Applied and Environmental Soil Science*.
5. **Solokha, M., Pereira, P., Symochko, L., et al. (2023–2025).** *Russian-Ukrainian war impacts on the environment: Evidence from chernozem soil contamination and microbial disruption.* *Science of the Total Environment* / *MDPI*.
