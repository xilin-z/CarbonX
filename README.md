# CarbonX

**Industrial Carbon Twin · Interactive Decarbonization Explorer**

**Project version: 2026.12.1**

[**Explore the website**](https://xilin-z.github.io/CarbonX/) · [**Watch the introduction**](#video-1-where-does-carbon-go) · [**GitHub repository**](https://github.com/xilin-z/CarbonX)

![AI-generated concept illustration of a steelworks, capture equipment, and a CO2 transport line](steelworks-carbon-capture-ai.webp)

*Figure 1. Steelworks carbon-capture concept. Source: Xilin Zheng, AI-generated illustration supplied by the project author. The plant layout is conceptual; numerical results are available in the interactive simulator.*

## Contents

- [Project overview and introduction video](#project-overview)
- [Carbon and CCUS context](#carbon-and-ccus-context)
- [Explore the platform and website walkthrough](#explore-the-platform)
- [Quick start](#quick-start)
- [User guide](#user-guide)
- [Methodology](#methodology)
- [California and Massachusetts: CCUS comparison](#california-and-massachusetts-ccus-comparison)
- [Analyst and research features](#analyst-and-research-features)
- [Run locally](#run-locally)
- [Troubleshooting](#troubleshooting)
- [References and image credits](#references-and-image-credits)

## Project overview

**Follow the carbon from industrial source to storage, and explore what different decarbonization choices change.**

CarbonX is an interactive web prototype that connects a conceptual industrial plant, carbon accounting, geographic screening, and project economics. Using an illustrative steel plant, it helps users investigate how energy efficiency, low-carbon electricity, electrification, and carbon capture, utilization, and storage (CCUS) affect emissions, energy demand, and costs.

The project makes carbon flows visible and connects them to decisions: where emissions arise, how much CO₂ is captured, how much is avoided, and how financial assumptions change the apparent attractiveness of a pathway. It supports classroom presentations, independent learning, and exploratory scenario analysis.

### Video 1: Where Does Carbon Go?

[**▶ Play the project introduction — 1:03**] https://github.com/user-attachments/assets/b72ed36e-30d5-4aa2-9201-313e575bea36


The opening clip introduces the project's carbon question and the CCUS chain. Watch it before exploring how the website represents emissions, capture, and storage.

[Repository copy](Part1_Intro_to_WhereDoesCarbonGo.mp4)

> **Current release:** a standalone frontend preview. Plant data, emission factors, technology costs, and geological scenery are illustrative. Results are conditional model calculations; the prototype has not been validated as a facility inventory, reservoir model, or investment assessment.

## Carbon and CCUS context

CarbonX follows carbon through industrial production, capture, compression, transport, and storage or utilization. The wider CCUS system also connects power, heating, and atmospheric carbon removal. The reference graphic below introduces that wider context; CarbonX's current quantitative template focuses on an illustrative steel plant.

![CCUS and Net Zero infographic showing industrial capture, compression, transport, utilization, and geological storage](ccus-net-zero-wilkes.webp)

*Figure 2. “CCUS & Net Zero.” Image credit: **Dr Mathew Dennis Wilkes**. The same graphic appears as Figure 1, “Explaining CCUS,” on p. 13 of the UK Department for Energy Security and Net Zero's **Carbon Capture, Usage and Storage: A Vision to Establish a Competitive Market** (2023). [Official report page](https://www.gov.uk/government/publications/carbon-capture-usage-and-storage-a-vision-to-establish-a-competitive-market) · [Figure in the report](https://assets.publishing.service.gov.uk/media/6594718a579941000d35a7bf/carbon-capture-usage-and-storage-vision-to-establish-a-competitive-market.pdf#page=13).*

The graphic includes direct air capture and bioenergy with CCS. These provide context for discussing carbon removal; they are outside the current plant simulation. Capturing fossil CO₂ at a stack and removing atmospheric CO₂ require different accounting.

## Explore the platform

Use the navigation bar at the top of the [website](https://xilin-z.github.io/CarbonX/) to move between four views.

| View | What it offers |
| --- | --- |
| **Home** | A visual introduction to industrial emissions, the CCUS chain, capture energy, storage permanence, and the difference between captured and avoided CO₂. |
| **Map** | A U.S. readiness screening layer and a separate layer of conceptual steel-plant scenarios, with regional selection, scenario controls, and CSV export. |
| **3D Plant** | An interactive plant and geological cutaway, equipment inspection, animated carbon routes, a guided tour, and carbon-accounting comparisons. |
| **Scenario and Finance** | Editable physical and financial assumptions, annual cash flows, NPV, IRR, payback, sensitivity analysis, Monte Carlo simulations, and PDF reporting. |

The current plant template represents a blast furnace–basic oxygen furnace (**BF–BOF**) pathway, with a reference output of **2.0 million tonnes of steel per year**. Selected conceptual locations can scale that template. Other industrial sectors are discussed in the introduction, but they are not separately calibrated plant models in this release.

### Video 2: Website walkthrough

[**▶ Play the recorded website walkthrough — 2:06**](https://xilin-z.github.io/CarbonX/carbon_Website_intro.mp4)

This recorded tour shows the illustrative 3D plant and the scenario and finance controls. Follow the equipment view, then see how changes to energy, capture, costs, policy assumptions, and timing are entered into the interface.

Open the [live website](https://xilin-z.github.io/CarbonX/) alongside the video to try the controls yourself. The quick start and detailed user guide below provide the operating steps.

[Repository copy](carbon_Website_intro.mp4)

## Quick start

1. Open [CarbonX](https://xilin-z.github.io/CarbonX/).
2. Start on **Home** to follow the source → capture → transport → storage/utilization chain.
3. Open **Map** to inspect readiness scores or choose an illustrative plant scenario.
4. Open **3D Plant**, click equipment, and follow the guided steps.
5. Open **Scenario and Finance**, edit assumptions, compare results, and export a report.

The main calculations run in your browser. No account, API key, wallet, or payment is needed for this workflow. A desktop browser with WebGL support provides the most practical experience for exploring the 3D scene.

## User guide

### 1. Understand the carbon story

On **Home**, explore the CCUS illustration and the captured-versus-avoided explainer. Change the electricity and storage-loss controls to see why capture energy and storage retention matter.

These explainers introduce the accounting principles behind the project. Their illustrative values should be read separately from the plant simulator's outputs.

### 2. Explore the U.S. map

The map has two distinct layers:

| Layer | How to use it | How to interpret it |
| --- | --- | --- |
| **Workbook regions (100)** | Click a state or regional dot, or use the state and region selectors. Open the radar chart to inspect six screening dimensions. | Embedded workbook scores cover permits, storage, water, transport, economics, and industrial clustering. Each dimension is scored 0–6, for a total of 36. Regional markers are positioned schematically. |
| **Illustrative plants (15)** | Select a conceptual plant, choose a scenario preset, and adjust the evaluation year and intervention assumptions. | These are synthetic plant scenarios. Their emissions are not measured facility data or U.S. industrial totals. |

Readiness colors use the prototype's screening thresholds: **red 0–17**, **amber 18–23**, and **green 24–36**. A higher score indicates stronger screening evidence within the workbook; it does not establish permitting approval or technical feasibility. Scores do not drive the emissions or financial calculations.

In the illustrative plant layer:

- Choose **Business as usual**, **Renewables transition**, **CCS-led transition**, **Electrification + efficiency**, or **Integrated decarbonization**.
- Adjust solar, wind, other low-carbon power, efficiency, electrification, CCS, carbon price, start year, and deployment duration.
- Change the target year within **2025–2050** and compare **Emissions** with **Abatement**.
- Use **Export CSV** to download the modeled plant-scenario table for the selected year. This exports scenario data, not the readiness workbook.

Drag to pan, scroll to zoom, and use **Fit U.S.** to reset the map view.

### 3. Walk through the 3D plant

Open **3D Plant** and select equipment directly, through its label, or through **Search equipment**. The information panel offers **Asset**, **Carbon ledger**, **Compare**, **Cost**, and **Limits** tabs.

| Control | Action |
| --- | --- |
| **Pan** | Drag to move across the site. |
| **Orbit** | Drag to rotate the view. |
| **Focus orbit** | Select equipment and rotate around it. |
| Mouse wheel / **+ / −** | Zoom in or out. |
| **Realistic / Carbon heat** | Switch the visual display mode. |
| **GROUND / DEPTH** | Move into the conceptual underground section. |
| **Surface / Storage / Section / Offshore** | Jump to preset views. |
| **High detail / Landscape** | Adjust scene detail and surrounding scenery. |

The animation uses **brown for incoming fuel carbon**, **orange for released CO₂**, and **teal for captured CO₂**. Enable **Install CCS (capture + storage)** to explore the capture route. The scene is conceptual and not to scale; it does not simulate fluid flow or reservoir behavior.

For a structured demonstration, follow the seven steps: **Baseline → Follow carbon → Efficiency → Clean power → Add CCS → Compare → Cost & limits**. These steps change scenario settings, so check your inputs afterward if you are preparing a specific case.

### 4. Build a scenario and examine the economics

Open **Scenario and Finance** and edit the numerical input fields. Review four groups of physical assumptions:

- **Electricity supply:** solar, wind, other low-carbon electricity, and the fossil-generation emission factor.
- **Fuel and process:** electricity demand, efficiency improvement, and eligible heating electrification.
- **Carbon capture and storage:** CCS installation, capture rate, capture electricity demand, and 100-year storage retention.
- **Policy and timing:** carbon price, CAPEX subsidy, adoption start year, and deployment duration.

Then adjust the financial assumptions, including discount rate, capital and operating costs, electricity cost, transport loss, utilization share, and hypothetical revenues or policy value.

Read the cash-flow charts alongside **Project NPV**, **Gross CAPEX**, **Annual OPEX**, **IRR**, **Portfolio LCOC**, and **Payback**. NPV discounts annual cash flows; the payback display uses cumulative undiscounted cash flow. An undefined IRR or unreached payback can be a valid model outcome.

Use the energy/carbon flow diagram to trace **GWh/year** or **Mt CO₂e/year**. Switch between the two views, hover for values, and select a node to highlight its connections.

### 5. Test uncertainty and export results

1. Review **One-at-a-time NPV sensitivity** to see how individual assumptions affect NPV.
2. Set **Monte Carlo uncertainty** and choose **250**, **500**, or **1,000** trials.
3. Click **Run Monte Carlo** to generate the NPV distribution and the scenario page's IRR–NPV scatter plot.
4. After changing inputs, rerun the simulation for the new case.
5. Click **Download PDF report** on **Scenario and Finance** to save assumptions, charts, and annual scenario tables. Run Monte Carlo first if you want its results included.

Monte Carlo uses seeded, independently sampled triangular variations around selected assumptions. Percentiles and category frequencies describe those assumed distributions; they are not calibrated confidence intervals or observed project success rates. In the scatter plot, **Positive**, **Baseline**, and **Redline** are display categories based on modeled NPV and IRR.

## Methodology

CarbonX uses **scenario analysis and simulation** to connect physical carbon flows with the timing and costs of industrial decarbonization. Its methods are implemented in the embedded JavaScript engines in [index.html](index.html). The external graphics in this README support explanation and design context; they do not supply the demo's numerical parameters.

### 1. Carbon and Energy Accounting

The reference is an illustrative BF–BOF steel plant producing 2.0 Mt of steel annually, with scaling for conceptual sites. The model separates direct plant emissions, an electricity supply-mix emissions proxy, and the energy required for capture and compression. Where the chain extension is applied, it also tracks transport loss, utilization routing, and storage retention.

The business-as-usual reference disables added efficiency, electrification, and CCS measures and uses the template electricity mix. It provides a counterfactual for comparing interventions within the same plant context.

The industrial Sankey diagram below provides an external reference for tracing energy inputs, conversion processes, and end uses. It is drawn from Forum Energii's analysis of Polish industry. CarbonX uses its own illustrative plant assumptions for calculation.

![Original Forum Energii Sankey diagram showing industrial energy inputs, transformations, and end uses](forum-energii-industrial-energy-flows.jpg)

*Figure 3. “Sankey diagram of energy flows in industry.” Source: **Marcin Dusiło / Forum Energii** (2024), *Industrial decarbonisation: where to begin for Poland?*, Figure 13, p. 15. This file is the original embedded image extracted from the official report, at 2041 × 1036 pixels. [Publication](https://www.forum-energii.eu/en/industrial-decarbonisation-where-to-begin-for-poland) · [Original figure in the report](https://www.forum-energii.eu/en/download/download/industrial-decarbonisation-where-to-begin-for-poland#page=15) · [Linked interactive story](https://public.flourish.studio/story/2649202/).*

### 2. Scenario Analysis

Users test business as usual, cleaner electricity, CCS-led deployment, electrification and efficiency, or an integrated pathway. Adjustable inputs include the electricity mix, process efficiency, eligible heating electrification, capture rate, capture energy penalty, and storage retention.

For a controlled comparison, hold plant size, evaluation year, and unrelated assumptions constant while changing the intervention of interest. Avoided emissions are the difference between the baseline and scenario under the applicable accounting boundary:

```math
E_{\mathrm{avoided},t} = E_{\mathrm{BAU},t} - E_{\mathrm{scenario},t}
```

This comparison accounts for the electricity needed to operate capture equipment. Gross captured CO₂ therefore differs from net avoided emissions.

The En-ROADS screenshot below provides an external example of an interface that connects adjustable assumptions with visible scenario outcomes.

![Original En-ROADS screenshot showing energy supply, greenhouse gas emissions, policy controls, and a temperature scenario](enroads-climate-simulator.jpg)

*Figure 4. **En-ROADS Climate Solutions Simulator**. Screenshot source: **Matthew Lynch / Ivey Business School** (April 25, 2022), “Ivey climate event uses innovative simulator to chart the course to net zero.” [Original article](https://www.ivey.uwo.ca/sustainability/news/2022/04/latest-ivey-climate-event-uses-innovative-simulator-to-chart-the-course-to-net-zero/) · [Original image file](https://www.ivey.uwo.ca/media/nprf5ua1/en-roads-full-image-resized.jpg) · [Simulator documentation and developer credits](https://docs.climateinteractive.org/projects/en-roads/en/latest/).*

En-ROADS is an external global climate simulator developed by Climate Interactive and partners. The temperature result in Figure 4 belongs to that external example; CarbonX calculates illustrative plant-level scenarios and does not run the En-ROADS model.

### 3. Simulate deployment through time

The model evaluates annual pathways from **2025 to 2050**. A user-selected start year and deployment duration define a linear ramp from the reference configuration toward the selected interventions. Efficiency gains, electrification, cleaner power shares, and capture deployment evolve with that ramp.

This makes timing visible: two cases with similar eventual technology settings can accumulate different emissions and cash flows if deployment begins at different dates or takes longer.

### 4. Calculate project cash flows

Simplified techno-economic analysis connects capture, transport, storage, utilization, and energy upgrades to assumed capital and operating costs. Annual cash flow combines hypothetical receipts and savings, operating expenditure, investment, and subsidies:

```math
CF_t = \mathrm{Receipts}_t + \mathrm{Savings}_t - \mathrm{OPEX}_t - \mathrm{CAPEX}_t + \mathrm{Subsidy}_t
```

Here, “receipts” excludes savings, so the two terms are counted once. The interface's **Revenue + savings** series combines them. NPV discounts those annual cash flows to the 2025 base year:

```math
\mathrm{NPV} = \sum_{t=2025}^{2050} \frac{CF_t}{(1+r)^{t-2025}}
```

where $r$ is the selected discount rate, initially 8%. The model also calculates IRR, undiscounted payback, and cost-per-tonne indicators. Its cash-flow horizon excludes tax, debt financing, inflation, and terminal value.

### 5. Examine sensitivity and uncertainty

**One-at-a-time sensitivity analysis** varies individual assumptions around the current case to identify which inputs most affect NPV.

**Monte Carlo simulation** varies selected physical and financial inputs using seeded, independent triangular multipliers. Users choose 250, 500, or 1,000 trials and an uncertainty range. The resulting distributions summarize how outcomes change under those assumed variations. The distributions have not been fitted to observed project data, and their percentiles are not empirical confidence intervals.

### 6. Communicate results through flows and a 3D scene

The interactive scene links equipment inspection to carbon-accounting outputs. Sankey-style diagrams show the magnitude and direction of energy or carbon flows in separate unit-consistent views. Guided comparisons help users connect changes in plant operation to residual emissions, capture energy, storage assumptions, and costs.

### 7. Keep calculation and explanation traceable

Numerical results are produced by deterministic calculation engines. The analyst interface explains structured outputs, with a labeled template fallback in the public preview. The saved Flashpoint workflow provides exploratory research context; its current snapshot contains no usable stakeholder answer sets. These research records are not a validation dataset for the physical or financial model.

### Reading outputs and recognizing limits

| Item | Interpretation |
| --- | --- |
| **Emissions and carbon flows** | Usually Mt CO₂e/year; check each chart's label. |
| **Energy** | GWh/year; capture electricity assumptions use MWh/t CO₂. |
| **Finance** | Constant 2025 USD millions, unless a per-tonne or electricity-price unit is shown. The starting discount rate is 8% and is editable. |
| **Captured vs. avoided** | Gross capture differs from avoidance after accounting for electricity emissions and the applicable chain/storage adjustments. |
| **Capture vs. removal** | Capturing fossil CO₂ at a plant prevents some emissions; it does not remove CO₂ already in the atmosphere. |
| **Storage retention** | A 100-year injection-cohort assumption. Its loss adjustment is assigned to the capture year, rather than representing measured annual leakage. |
| **Carbon price** | Changes hypothetical financial value; it does not directly change physical emissions. |

The embedded views are prototype snapshots. In particular, the dedicated **Scenario and Finance** report retains separate plant-ledger and finance-routing boundaries, including limitations in utilization treatment. Review its table footnotes before comparing quantities across views. Recheck inputs and the selected year whenever you switch modules.

The model excludes a full lifecycle inventory, upstream Scope 3 emissions, CO₂ transport/injection energy, detailed grid dispatch, and reservoir constraints. Cost and policy inputs are assumptions, including any monetized avoided emissions; they do not establish eligibility for actual tax credits or carbon credits.

## California and Massachusetts: CCUS comparison

### Video 3: Closing comparison

[**▶ Play the California–Massachusetts comparison — 0:30**](https://xilin-z.github.io/CarbonX/Closing_CA_vs_MA.mp4)

The closing clip compares the California and Massachusetts contexts presented in the project, focusing on how geology, permitting, and policy frame different decarbonization options.

Use it as a discussion of the evidence needed to move from a conceptual pathway to a specific site. This regional discussion accompanies the prototype; the current calculation engine continues to use the illustrative BF–BOF plant assumptions described in Methodology.

[Repository copy](Closing_CA_vs_MA.mp4)

## Analyst and research features

| Feature | Availability in the public preview |
| --- | --- |
| Physical and financial simulations | Calculated locally in the browser. |
| **Explain & outlook** | Provides a labeled, rule-based template summary when the connected LLM capability is unavailable. The public standalone preview does not provide a configured live LLM service. |
| **Flashpoint Research Insights** | Shows a saved workflow snapshot for AI-simulated stakeholders, labeled exploratory research. It reports 12 completed records, zero usable answer sets, and blocked analysis. These records are not human survey evidence. |
| Research generation, refresh, and import | Require the separate server application. Buttons in this preview display guidance and do not execute live research requests. |

The saved research study is historical and does not update when simulator inputs change. No stakeholder preferences or missing responses should be inferred from its completion count.

## Run locally

The repository distributes the frontend as a single HTML bundle. With Git and Python 3 installed:

```bash
git clone https://github.com/xilin-z/CarbonX.git
cd CarbonX
python3 -m http.server 8000
```

Open [http://localhost:8000/](http://localhost:8000/) and use the top navigation. Stop the server with `Ctrl+C`.

There is no dependency-installation or build step for this frontend. Some preview text mentions `npm start` for server features; this repository contains no `package.json` or server application, so that command does not apply to this checkout.

| File | Contents |
| --- | --- |
| [index.html](index.html) | Standalone wrapper with embedded Home, Map, 3D Plant, and Scenario and Finance pages, calculation engines, styles, and visual assets. |
| [README.md](README.md) | Project overview and usage guide. |
| [steelworks-carbon-capture-ai.webp](steelworks-carbon-capture-ai.webp) | Author-supplied AI-generated concept illustration; Figure 1. |
| [ccus-net-zero-wilkes.webp](ccus-net-zero-wilkes.webp) | CCUS reference graphic credited to Dr Mathew Dennis Wilkes; Figure 2. |
| [forum-energii-industrial-energy-flows.jpg](forum-energii-industrial-energy-flows.jpg) | Original Forum Energii energy-flow graphic from its report; Figure 3. |
| [enroads-climate-simulator.jpg](enroads-climate-simulator.jpg) | Original En-ROADS screenshot published by Ivey Business School; Figure 4. |
| [Part1_Intro_to_WhereDoesCarbonGo.mp4](Part1_Intro_to_WhereDoesCarbonGo.mp4) | Project introduction and carbon pathways · 1:03. |
| [carbon_Website_intro.mp4](carbon_Website_intro.mp4) | Recorded website walkthrough · 2:06. |
| [Closing_CA_vs_MA.mp4](Closing_CA_vs_MA.mp4) | Closing regional comparison · 0:30. |

The four README image files are stored beside **README.md** at the repository root. Keep their filenames unchanged so the relative image links resolve.

The three video files are also stored at the repository root. The play links open the hosted MP4 clips; the repository-copy links provide an alternative route to the same files. Watch them in order for a **3:39** overview, or open an individual clip in its relevant section.

The internal page names are embedded resources, not separate deployed HTML files. Navigate through the website rather than constructing URLs such as `/twin.html`.

## Troubleshooting

| Issue | What to check |
| --- | --- |
| The 3D scene is blank or slow | Check WebGL support and browser hardware acceleration. Reduce **High detail** or turn **Landscape** off. |
| CCS sliders appear to have no effect | Enable CCS and choose a year after deployment begins. Capture settings do not affect physical results when capture is off. |
| Financial charts are flat | Check whether the scenario is business as usual, has no deployed measures, or starts after the year being inspected. |
| An input is rejected | Enter a complete number within its displayed range. Invalid edits retain the last valid scenario. |
| A research button only shows a message | This is the standalone preview; live research and imports need the separate server application. |

## References and image credits

### Scientific background

The website's CCUS explanation draws on the following background sources. **The demo's numerical coefficients are illustrative placeholders, not values validated by these publications.**

1. Intergovernmental Panel on Climate Change (IPCC). (2005). *Carbon Dioxide Capture and Storage*. B. Metz, O. Davidson, H. de Coninck, M. Loos, and L. Meyer (Eds.). Cambridge University Press. [Official report](https://www.ipcc.ch/report/carbon-dioxide-capture-and-storage/).
2. Bui, M., et al. (2018). Carbon capture and storage (CCS): the way forward. *Energy & Environmental Science, 11*, 1062–1176. Royal Society of Chemistry. [https://doi.org/10.1039/C7EE02342A](https://doi.org/10.1039/C7EE02342A).

### Image sources

3. Zheng, X. (n.d.). *Steelworks carbon-capture concept* [AI-generated illustration]. Image supplied by the project author; Figure 1 in this README.
4. Department for Energy Security and Net Zero. (2023, December 20). *Carbon Capture, Usage and Storage: A Vision to Establish a Competitive Market*. Figure 1, “Explaining CCUS,” p. 13; graphic titled “CCUS & Net Zero,” credited to **Dr Mathew Dennis Wilkes**. [Official publication](https://www.gov.uk/government/publications/carbon-capture-usage-and-storage-a-vision-to-establish-a-competitive-market). Shown as Figure 2 in this README.
5. Dusiło, M. (2024). *Industrial decarbonisation: where to begin for Poland?* Forum Energii. Figure 13, “Sankey diagram of energy flows in industry,” p. 15. [Publication](https://www.forum-energii.eu/en/industrial-decarbonisation-where-to-begin-for-poland) · [Report PDF](https://www.forum-energii.eu/en/download/download/industrial-decarbonisation-where-to-begin-for-poland#page=15) · [Linked interactive story](https://public.flourish.studio/story/2649202/). The original embedded report image is reproduced as Figure 3 in this README.
6. Lynch, M. (2022, April 25). *Ivey climate event uses innovative simulator to chart the course to net zero*. Ivey Business School, Centre for Building Sustainable Value. [Original article](https://www.ivey.uwo.ca/sustainability/news/2022/04/latest-ivey-climate-event-uses-innovative-simulator-to-chart-the-course-to-net-zero/) · [Original screenshot](https://www.ivey.uwo.ca/media/nprf5ua1/en-roads-full-image-resized.jpg). Screenshot reproduced as Figure 4 in this README.
7. Chikofsky, J., et al. (2026). *En-ROADS User Guide*. Climate Interactive. [Documentation](https://docs.climateinteractive.org/projects/en-roads/en/latest/). Developer credits name Climate Interactive, Ventana Systems, the UMass Lowell Climate Change Initiative, and MIT Sloan. This documents the external simulator shown in Figure 4.

Online image sources were checked on **December 4, 2026**. Figure 3 was extracted directly from the official PDF, and Figure 4 was downloaded from Ivey's original image URL. Figures 2–4 are attributed third-party material; Figure 1 is the author's AI-generated concept illustration.

### Model data provenance

The embedded readiness dataset identifies its source as **US_CCUS_Commercial_Readiness_50_States.xlsx** and includes 50 state records and 100 regional records. It is user-supplied screening material whose underlying evidence has not been independently audited. The workbook itself is not included in this repository. Conceptual plant locations, scenario outputs, and financial results are separate illustrative model content.

### Project video credits

The three project-supplied videos are linked in their corresponding sections: the introduction, website walkthrough, and closing California–Massachusetts comparison. Their durations were checked against the supplied files. The walkthrough records the prototype's interface; its displayed quantities remain subject to the model boundary and assumptions above.

---

**Explore CarbonX:** [https://xilin-z.github.io/CarbonX/](https://xilin-z.github.io/CarbonX/)
