# AgriVolt Studio

**A browser-based techno-economic simulator for agrivoltaic systems — co-located solar generation and crop production on the same land.**

🔗 **[Live demo → agrivolt-studio.vercel.app](https://agrivolt-studio.vercel.app)**

> This repository is a technical showcase. It documents the architecture, physics, and validation methodology of AgriVolt Studio. The source is not public.

---

## What it does

Agrivoltaic projects are hard to evaluate because the two revenue streams interact: every panel that generates electricity also casts shade that changes crop yield, soil water balance, and irrigation demand. Standard hybrid-energy tools model the electrical system in detail and treat land as a constraint. Standard agronomic tools model the crop and treat shade as a static input.

AgriVolt Studio couples them. An 8760-hour energy dispatch simulation runs against a geometric shading model whose hourly output feeds a crop growth and water-balance model, and both sides resolve into a single **Land Equivalent Ratio (LER)** — the headline metric for whether co-location beats dedicating the land to one use or the other.

Everything runs client-side in the browser. Draw a field on a map, place solar rows over crop rows, and get an hourly simulation with full financials.

---

## Screenshots

| | |
|---|---|
| ![Field layout](docs/img/01-field-layout.png) | ![3D scene](docs/img/02-scene-3d.png) |
| ![LER summary](docs/img/03-ler-summary.png) | ![Optimizer results](docs/img/04-optimizer.png) |

---

## Modelling stack

### Irradiance and shading

The plane-of-array irradiance chain is **geometric end to end — no empirical fit constants.**

- **Inter-row beam self-shading** via the shadow-height relation of Bany & Appelbaum (1987), applied hourly to the beam component as a function of solar position, tilt, azimuth, and row pitch.
- **Inter-row diffuse masking** via the Hottel cross-string sky view factor, applied to the diffuse component.
- **Ground cover ratio** computed on a module slant-area basis, following PVsyst / SAM / NREL convention rather than ground projection, and derived from actual crop-row indices and spacing rather than a configured constant.

An earlier version used a linear GCR-fitted loss term capped at 18% with no sun dependence. It was retired rather than tuned — see [Methodology](#methodology) below.

### Crop growth

- **SIMPLE crop model** (Zhao et al., 2019) with planting-window offset, maturity freeze, and logistic canopy ramp.
- Ten crops parameterised with planting DOY, crop class, fresh/dry conversion, and yield basis.
- **Shade response** is handled by per-crop Agrivoltaic Yield (AVY) response curves interpolated against season-mean shade — not annual mean, since shade outside the growing season doesn't affect yield.
- AVY curves are treated as *empirically measured field responses* and are **not** multiplied by separate PAR, temperature, or evapotranspiration terms. Doing so double-counts the same physical effect; an earlier build did exactly this and overcounted by roughly 4x.

Each crop row carries a **confidence label** and per-trial citations. Where the literature is thin or greenhouse-only, the label says so rather than the number implying precision it doesn't have.

### Water and agronomy

- **FAO-56** root-zone depletion balance with climate-derived defaults for planting date and root depth.
- Five deficit-irrigation levels coupled to yield through **FAO-33** Ky factors.
- **Saxton & Rawls (2006)** pedotransfer functions for soil hydraulic properties, driven by SoilGrids texture data.

### Dispatch and reliability

- 8760-hour hourly simulation: POA irradiance, generation, load, battery state of charge, generator dispatch.
- Grid-tied, hybrid, and off-grid configurations, with an export/interconnection limit applied after load, battery, and fleet charging claim available surplus.
- Bounded elastic EV-fleet charging (committed minimum plus surplus-only opportunistic charging).
- Reliability reported as **EUE** and **LOLH** alongside capacity shortage, benchmarked against PJM planning criteria.
- Carbon accounting on *utilised* renewable energy only, with a user-editable grid carbon intensity.

### Economics and optimisation

- NPV, IRR, LCOE, payback, and a full 25-year cash-flow projection, including crop revenue on a dry or fresh basis.
- **Energy LER** uses a dedicated-PV-only reference following Dupraz et al. (2011), rather than a maximum-packing benchmark. Packing ratio is retained separately as a labelled secondary metric — it answers a different question and shouldn't be smuggled into the headline number.
- **Optimizer** sweeps the design space and ranks single-objective on NPV, with hard constraint filters (maximum capacity shortage, minimum renewable fraction, minimum crop LER) rather than weighted scoring.

A composite weighted score preceded the NPV ranking and was removed. Its LCOE term compressed the entire realistic $0.05-0.06/kWh range into 34.0-34.9 out of 35, meaning an 11% cost difference moved the score by 0.1 while renewable fraction swung it by 20. It looked more sophisticated than single-objective NPV and was substantially less defensible.

---

## Validated baseline

Every physics change is regression-tested against a rebuilt reference scenario with exact numeric comparison, not visual inspection.

**1.00 ha, Fresno CA (36.73, -119.79), 75 cm crop rows, 545 W commercial module, 1P x 2-high, 31 deg tilt, 180 deg azimuth, 7 rows, 16.3 m pitch, 588 racks**

| Metric | Value |
|---|---|
| Module GCR | 0.279 (641 kW/ha) |
| Specific yield | 1,771 kWh/kW (1,135,099 kWh/yr) |
| Shade | 29.2% annual, 17.0% growing season |
| Crop yield | 98% of open-field, 6,041 kg/ha dry |
| **Land Equivalent Ratio** | **2.03** (crop 0.98 + energy 1.05) |
| Packing ratio | 0.57 |

---

## Engineering

Vanilla JavaScript, no build step, no framework. Three.js for the 3D scene, Leaflet for mapping, jsPDF for report export. Serverless functions handle third-party API calls and AI-assisted analysis.

**Data sources:** NASA POWER (climate and TMY), OpenEI (utility rate schedules), SoilGrids ISRIC (soil texture).

Performance work has been a significant thread. The simulator handles full field scale — around 17,700 placed objects — in the browser. Notable optimisations:

- Bulk row placement was **O(n^2)** because the renderer refreshed once per row inside the placement loop. Deferred rendering with a single flush brought full-field placement from "hangs at row 11" to instant.
- Shade geometry (polygon tests, row pitch, row cover, transform) was recomputed every simulated hour — roughly **78 million redundant operations per run**. Now cached on a composite invalidation key.
- Map rendering went from one Leaflet layer per rack (35,400 layers) to **one polyline per solar row (50 layers)**, with index parity preserved for hit-testing.
- The agronomy 3D heatmap builds one mesh per rack and is opt-in above 3,000 racks. Instanced rendering is the known fix and is deliberately deferred rather than half-done.

---

## Methodology

The modelling discipline matters more than any individual number, so it's stated explicitly:

**Parameters are never tuned to hit a benchmark.** When the model disagrees with a published figure, the disagreement is reported with a confidence label. It is not closed by adjusting a coefficient until it matches. The SIMPLE model currently over-predicts tomato fresh biomass at 120.8 t/ha against a 110 t/ha California benchmark — that flag fires in the UI rather than being suppressed.

**Every physics parameter traces to a primary source.** No fit constants without attribution. When a value was found to be attributed to a paper that didn't support it — a tomato shade-response row cited to a lettuce trial that never tested tomato — the row was rebuilt from trials that did, and its confidence label was downgraded to reflect that the supporting evidence is greenhouse-based.

**The recurring defect class is duplicated calculation, not typos.** Two `pointInPolygon` definitions with transposed coordinates. Three separate peak-detection routines sharing the same logic error. Two field-average irrigation calculations. The pattern is always the same: a fix lands in one place while a parallel or fallback path keeps the old logic alive. The working rule is to grep for every computation of a quantity before patching any one of them, and to read the consumer before patching the producer.

**A number that looks more sophisticated is not automatically more correct.** Several rejected features — a zone-weighted irrigation model with uncited shade heuristics, the composite optimizer score — looked more detailed than what they'd have replaced and were less defensible.

---

## References

- Bany, J. & Appelbaum, J. (1987). The effect of shading on the design of a field of solar collectors. *Solar Cells*, 20(3).
- Dupraz, C. et al. (2011). Combining solar photovoltaic panels and food crops for optimising land use. *Renewable Energy*, 36(10).
- FAO Irrigation & Drainage Paper 33 — *Yield response to water*.
- FAO Irrigation & Drainage Paper 56 — *Crop evapotranspiration*.
- Gent, M. P. N. (2007). Effect of shade on quality of greenhouse tomato. *Journal of the American Society for Horticultural Science*.
- Hottel cross-string method for radiation view factors.
- Kujawa, S. et al. (2025). Tomato response under partial shading in agrivoltaic configuration.
- Saxton, K. E. & Rawls, W. J. (2006). Soil water characteristic estimates by texture and organic matter. *Soil Science Society of America Journal*, 70(5).
- Zhao, C. et al. (2019). A SIMPLE crop model. *European Journal of Agronomy*, 104.

---

## Status

Active development. The simulator is functional end to end; open work is tracked privately and includes instanced 3D rendering, verification of remaining crop shade-response rows against primary trials, and multi-crop rotation support.

**Author:** Amir Kouravand
