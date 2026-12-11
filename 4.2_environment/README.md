
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
*Give one‑sentence findings for (a) the data‑centre operator or (b) the digital platform. State the single most impactful improvement you recommend to each, with one reason why it would help.*

Google’s physical (location-based) electricity footprint and freshwater cooling demand continue to grow alongside AI-driven data-centre expansion despite strong 24/7 carbon-free energy procurement, while Netflix’s digital carbon footprint is concentrated in Scope 3 third-party cloud compute and video delivery rather than direct operations. For Google, expanding automated carbon-aware workload shifting as the default across Google Cloud batch services would directly cut marginal grid emissions and summer evaporative water spikes without requiring new physical infrastructure. For Netflix, scheduling asynchronous AWS video encoding and machine-learning batch jobs during low-carbon grid hours and in low-intensity regions would materially reduce physical Scope 3 cloud emissions without degrading viewer streaming quality.

## 2) Case A — Data‑centre operator: <Google>

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)

- Total GHG emissions & Scope breakdown: In its 2024 Environmental Report (covering FY2023), Google reported total operational and value-chain emissions of approximately 14.3 million metric tons of $\text{CO}_2\text{e}$ (a 13% year-over-year increase driven primarily by data-centre energy consumption and supply-chain growth), broken down across Scope 1 (direct fuel combustion and refrigerants), Scope 2 (purchased electricity), and Scope 3 (capital goods, hardware manufacturing, and business travel).

- Location-based vs. market-based Scope 2: Google reports both accounting methods in its annual greenhouse gas inventory; while market-based Scope 2 emissions are substantially reduced through contractual renewable energy purchases, location-based Scope 2 emissions continue to scale alongside physical electricity demand in regional grids.

- Clean-power strategy (24/7 CFE): Rather than relying solely on annual renewable matching, Google targets 24/7 Carbon-Free Energy (CFE) on every grid where it operates by 2030, achieving an average global hourly CFE match of roughly 64% across its data centres in FY2023 (with several European and North American regions exceeding 85–90%).

- Water consumption & WUE: Google reports facility-level water withdrawal, discharge, and consumption, alongside fleet-wide Water Usage Effectiveness (WUE)—averaging approximately 1.1 litres per kWh of IT equipment energy in FY2023—and commits to replenishing 120% of the freshwater volume it consumes on average across its offices and data centres by 2030.

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

-Market-based (MB) accounting reflects the emissions of electricity after applying contractual instruments such as Power Purchase Agreements (PPAs) and Renewable Energy Certificates (RECs), whereas location-based (LB) accounting measures the actual physical emissions intensity ($\text{gCO}_2\text{e}/\text{kWh}$) of the local power grid where the servers draw electricity. For engineering decisions—such as choosing which region or time of day to run a workload.

-LB is the actionable metric because RECs do not change the physical generation mix on the local grid at the moment electricity is consumed. Google’s Google Cloud Carbon Footprint tool surfaces both LB and MB emissions at the project, product, and region level, allowing engineering teams to identify high-intensity regions and pair that data with Google’s carbon-free energy percentage (CFE%) metrics when scheduling batch workloads

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

-Siting and operating hyperscale data centres involves a persistent trade-off between latency, grid carbon intensity, and water stress. Placing compute close to dense population centres minimizes network latency for interactive services, but those metropolitan grids often rely heavily on natural gas or coal peaking plants, inflating LB emissions [3]. Conversely, shifting workloads to cleaner, wind- or hydro-rich regions can increase round-trip latency and strain transmission capacity. Cooling design introduces an acute energy–water trade-off: evaporative cooling towers significantly reduce Power Usage Effectiveness (PUE) and electricity demand compared to dry air-cooled chillers, yet they consume large volumes of potable or reclaimed freshwater and can trigger peak-day water spikes during summer heatwaves in water-stressed basins such as the U.S. Southwest or parts of Southern Europe.

## 3) Case B — Digital platform: <Netflix>

### 3.1 What’s public (policies, metrics)
*Summarise what the platform or its parent company reports about energy/carbon (by scope where applicable) and any relevant targets or initiatives. Use concrete numbers where possible and cite.*

-Emissions inventory & Scope breakdown: Netflix publishes annual Environmental, Social & Governance (ESG) reports (including its 2025 ESG Report, released June 2026) disclosing Scope 1, 2, and 3 greenhouse gas inventories across location-based, market-based, and target-based methodologies. Because Netflix operates an asset-light cloud model, its direct Scope 1 and 2 footprint (offices, production facilities, and leased colocation space) is relatively small—historically under 100,000 $\text{tCO}_2\text{e}$—while the vast majority of its emissions sit in Scope 3 (physical film/TV production, third-party cloud infrastructure on AWS, and ISP/user-device energy).

-Climate targets & decoupling strategy: Netflix has committed to cutting its operational and value-chain emissions roughly in half by 2030, while matching remaining annual emissions through verified natural climate solutions and renewable energy attributes.

-Infrastructure & CDN electricity split: Netflix’s streaming infrastructure relies on Amazon Web Services (AWS) for control-plane compute, personalization, and encoding, paired with its proprietary Open Connect Content Delivery Network (CDN), where Open Connect Appliances (OCAs) are embedded directly inside local Internet Service Provider (ISP) networks to minimize long-haul transit energy.

### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
*Identify the dominant workloads (e.g., video streaming vs. AI inference) and describe **one** realistic way to reduce LB emissions **without harming user experience** (e.g., time‑shifting non‑urgent batch work, region choice for background analytics, demand‑shaping during dirty hours). Cite at least one supporting source.*

-Netflix’s dominant workloads split into latency-sensitive real-time video delivery (serving evening peak streams from edge Open Connect servers) and deferrable backend batch compute (video transcoding/encoding pipelines, recommendation model retraining, and catalog analytics running on AWS). While live playback cannot be delayed without degrading Quality of Experience (QoE), video encoding and ML model training are ideal candidates for carbon-aware time- and region-shifting. By scheduling non-urgent encoding jobs and recommendation batch runs during periods of high renewable generation—or routing them to AWS regions with lower location-based grid intensity ($\text{gCO}_2\text{e}/\text{kWh}$)—Netflix can cut physical Scope 3 cloud emissions with zero impact on viewer buffering or stream startup times.

### 3.3 Water awareness (3–5 sentences)
*If the platform operates first‑party data centres (or relies heavily on hyperscalers in water‑stressed regions), note potential WUE/peak‑day implications. If no data is available, state that and explain what should be reported.*

-Netflix does not own or operate large hyperscale water-cooled data centres; instead, it relies on AWS cloud regions and colocation facilities for its backend compute and Open Connect edge caches. In its ESG disclosures, Netflix acknowledges that climate-driven water scarcity can affect outsourced data centres and physical productions, though it does not publish granular facility-level Water Usage Effectiveness (WUE) or peak-day water withdrawal figures for its cloud footprint. Because AWS now exposes customer-level water allocation data alongside carbon metrics in the AWS Sustainability Console and API, Netflix should begin reporting location-specific cloud water consumption—especially for workloads running in water-stressed regions—to provide full transparency over its indirect water footprint.

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**: *Write 2–4 sentences. Make it specific, feasible this year (e.g., expand region‑level LB transparency; heat‑reuse; publish WUE and peak‑day capacity; carbon‑aware job slots).*

-Executive Summary (Operator sentence): Google’s physical (location-based) electricity footprint and freshwater cooling demand continue to grow alongside AI-driven data-centre expansion despite strong 24/7 carbon-free energy procurement [1]; expanding default carbon-aware workload shifting across Google Cloud regions would directly cut marginal grid emissions without requiring new physical infrastructure.

-Recommendation — For the operator: Google should expand automated, carbon-aware scheduling from its internal Borg clusters to default configurations for non-urgent Google Cloud batch services (such as BigQuery and Vertex AI training jobs). By automatically deferring flexible compute windows by a few hours or routing jobs to low-LB-intensity regions, Google can reduce peak fossil-fuel dispatch and curb summer evaporative water spikes in water-stressed grids.

- **For the platform**: *Write 2–4 sentences. Example themes: default carbon‑aware scheduling for non‑urgent tasks; nudge background jobs to low‑carbon regions; lightweight formats/bitrates at no QoE loss; publish more granular impact data.*

-Executive Summary (Platform sentence): Netflix’s digital carbon footprint is concentrated in Scope 3 third-party cloud compute and video delivery rather than direct operations; shifting non-urgent AWS video encoding and machine-learning batch jobs to low-carbon grid hours and regions would reduce physical emissions without affecting viewer streaming quality.

-Recommendation — For the platform: Netflix should implement automated carbon-aware scheduling for its asynchronous AWS workloads—specifically multi-bitrate video encoding and recommendation model retraining—by using regional marginal grid-intensity signals to defer batch jobs out of fossil-heavy evening peak hours. Additionally, Netflix should ingest AWS’s newly available water allocation exports into its annual ESG report to disclose indirect water consumption in water-stressed cloud regions.

## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1.Google. 2024 Environmental Report (FY2023 data). https://sustainability.google/reports/google-2024-environmental-report/

2.Google. Data Centers: Water Stewardship & Facility Metrics.https://www.google.com/about/datacenters/efficiency/

3.International Energy Agency (IEA). Electricity 2024: Analysis and Forecast to 2026 (Data Centres and Data Transmission Networks).https://www.iea.org/reports/electricity-2024

4.Google Cloud. Carbon Footprint Reporting Documentation.https://cloud.google.com/carbon-footprint/docs

5.Mytton, D. Data centre water consumption (npj Clean Water).https://www.nature.com/articles/s41545-021-00101-w

6.Netflix. 2025 Environmental, Social & Governance (ESG) Report (June 2026).https://s22.q4cdn.com/959853165/files/doc_downloads/2026/6/2025-Netflix-Environmental-Social-Governance-Report.pdf

7. Netflix. Sustainability — Reaching Our Climate Targets.https://about.netflix.com/sustainability

8.Amazon Web Services (AWS). Integrate AWS carbon and water data into your ESG reporting (September 2026).https://aws.amazon.com/blogs/infrastructure-sustainability/integrate-aws-carbon-and-water-data-into-your-esg-reporting/

9.Amazon Sustainability. Water Stewardship & Data Center WUE Metrics.https://sustainability.aboutamazon.com/natural-resources/water

> **Tips**: Prefer recent operator/platform sustainability reports; electricity‑sector analyses (e.g., IEA/EIA); major cloud carbon‑tool docs (AWS CCFT / Google Carbon Footprint / Azure Carbon Optimisation). Match each number to an inline citation in the text like this: `[1]`.

---

## Optional appendix (delete if unused)
- **Figure A1**: *Intensity vs time for two regions with your recommended window highlighted.*
- **Data extraction notes**: *Where you pulled numbers from (page/table), any assumptions.*
- **Glossary (one‑liners)**: *LB, MB, WUE, Scope 1/2/3.*

---

### Formatting hints (delete after drafting)
- Use short paragraphs, bullets, and tables sparingly for clarity.
- Keep units consistent (e.g., gCO₂/kWh; kgCO₂). If you compute anything, show the formula.
- Prefer **location‑based** data for comparisons across regions/times; mention MB only to explain the accounting difference.
- Avoid vague claims (e.g., “green”, “sustainable”) unless backed by a specific metric and citation.
