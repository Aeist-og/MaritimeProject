# Data Sources and Provenance Specification
**Project:** SIH26138 — Green Fleet Optimization Platform  
**Document:** Master Data Inventory & Provenance Guide  
**Status:** Approved & Baselined  

---

## 1. Overview of Data Architecture

The platform integrates empirical sensor telemetry, international regulatory databases, metocean atmospheric/oceanic services, and commercial bunker market benchmarks. Every data point ingested, displayed, or computed carries an explicit provenance classification:
1. `MEASURED_TELEMETRY`: Raw or cleaned shipboard operational sensor readings.
2. `REGULATORY_STATUTE`: Binding legal emission factors and test cycles.
3. `METOCEAN_API`: Live or hindcast marine weather forecasts.
4. `MARKET_BENCHMARK`: Audited commodity bunker and power price assessments.
5. `SIMULATED_SCENARIO`: Synthesized fleet routing demands and vessel parameters.

---

## 2. Ingested Data Sources

### 2.1 FuelCast Maritime Dataset
* **Provenance:** Krohne Digital / arXiv:2510.08217 (*"FuelCast: Benchmarking Tabular and Temporal Models for Ship Fuel Consumption"*).
* **Repository URL:** [https://huggingface.co/datasets/krohnedigital/FuelCast](https://huggingface.co/datasets/krohnedigital/FuelCast)
* **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (**CC BY-NC-ND 4.0**).
* **Vessels Tracked:**
  - *Poseidon*: Large cruise ship (~85,000 GT, twin-screw diesel-electric).
  - *Triton*: Small expedition cruise ship (~15,000 GT).
  - *Ceto*: Offshore platform supply / support vessel (OSV, ~4,000 DWT).
* **Time Resolution:** Daily aggregate records and voyage intervals.
* **Target Metric:** Total daily fuel consumption ($F_{day}$, metric tonnes per day, $\text{t/day}$).
* **Primary Features:** Speed over ground (knots), Speed through water (knots), Draft mean (m), Significant wave height ($H_s$ in m), Wave direction ($^\circ$), Wave period (s), Wind speed ($V_w$ in m/s or knots), Wind direction ($^\circ$).
* **Data Processing Rules:**
  - Mandatory removal of leakage columns (`sea_hours`, `sailing_distance`, `total_co2`, `fuel_per_distance`).
  - Filtering of non-positive fuel consumption ($\le 0$) and zero-speed records.
  - Imputation of missing values ($\le 0.3\%$ of rows) using training-split median only.
  - No modified Parquet files are redistributed in compliance with CC BY-NC-ND 4.0.

### 2.2 EU MRV / EMSA Thetis-MRV Database
* **Provenance:** European Maritime Safety Agency (EMSA) / European Commission under Regulation (EU) 2015/757.
* **Access URL:** [https://mrv.emsa.europa.eu/](https://mrv.emsa.europa.eu/)
* **License:** European Union Public Sector Information (Open Government Data).
* **Coverage:** Over 12,000 commercial merchant vessels annually.
* **Key Fields:** IMO Ship identification number, Vessel name, Technical vessel type (Container, Bulk carrier, Chemical tanker, LNG carrier, Ro-Ro), Deadweight Tonnage (DWT), Energy Efficiency Design Index (EEDI) / Existing Vessel Index (EIV) in $\text{gCO}_2/\text{t}\cdot\text{nmi}$, Annual aggregate fuel consumption by type (HFO, LFO, MGO, LNG), Total distance traveled (nmi), Total hours spent underway at sea.
* **Application in Platform:** Provides ground-truth empirical scaling factors and baseline efficiency curves for commercial cargo vessels not covered by the 3-vessel FuelCast dataset.

### 2.3 IMO Life Cycle GHG (LCA) Guidelines & FuelEU Maritime
* **Provenance:**
  - International Maritime Organization (IMO) Resolution **MEPC.391(81)** (2024 Guidelines on Life Cycle GHG Intensity of Marine Fuels, superseding MEPC.376(80)).
  - European Parliament and Council Regulation **(EU) 2023/1805 (FuelEU Maritime)**.
* **Accounting Boundary:** Comprehensive **Well-to-Wake (WtW)** lifecycle intensity:
  $$\text{WtW} = \text{WtT (Well-to-Tank / Upstream)} + \text{TtW (Tank-to-Wake / Combustion)}$$
* **Gases Quantified:** Carbon dioxide ($\text{CO}_2$), Methane ($\text{CH}_4$), Nitrous oxide ($\text{N}_2\text{O}$) weighted by 100-year Global Warming Potential ($GWP_{100}$: $\text{CO}_2 = 1, \text{CH}_4 = 28, \text{N}_2\text{O} = 265$).
* **Official Factors Baselined:**
  - VLSFO: $91.4 \text{ gCO}_2\text{eq}/\text{MJ}$ ($3.747 \text{ tCO}_2\text{eq}/\text{tFuel}$)
  - MGO: $90.9 \text{ gCO}_2\text{eq}/\text{MJ}$ ($3.881 \text{ tCO}_2\text{eq}/\text{tFuel}$)
  - LNG (Otto medium-speed, $3.1\%$ slip): $88.5 \text{ gCO}_2\text{eq}/\text{MJ}$ ($4.345 \text{ tCO}_2\text{eq}/\text{tFuel}$)
  - Grey Methanol (Natural gas): $100.0 \text{ gCO}_2\text{eq}/\text{MJ}$ ($1.990 \text{ tCO}_2\text{eq}/\text{tFuel}$)
  - Bio-Methanol (RED II certified): $15.0 \text{ gCO}_2\text{eq}/\text{MJ}$ ($0.299 \text{ tCO}_2\text{eq}/\text{tFuel}$)
  - Green e-Methanol (Renewable H2 + DAC): $8.0 \text{ gCO}_2\text{eq}/\text{MJ}$ ($0.159 \text{ tCO}_2\text{eq}/\text{tFuel}$)
  - Green Ammonia (Electrolysis PtA): $10.0 \text{ gCO}_2\text{eq}/\text{MJ}$ ($0.186 \text{ tCO}_2\text{eq}/\text{tFuel}$)
  - Shore Power (EU Average Grid): $75.0 \text{ gCO}_2\text{eq}/\text{kWh}$ ($0.075 \text{ kgCO}_2\text{eq}/\text{kWh}$)
  - Shore Power (100% Dedicated Renewable): $5.0 \text{ gCO}_2\text{eq}/\text{kWh}$ ($0.005 \text{ kgCO}_2\text{eq}/\text{kWh}$)

### 2.4 Open-Meteo Marine Weather API
* **Provenance:** Open-Meteo GmbH & National Weather Services (ECMWF, NOAA GFS).
* **Access URL:** [https://marine-api.open-meteo.com/v1/marine](https://marine-api.open-meteo.com/v1/marine)
* **License:** Creative Commons Attribution 4.0 International (**CC BY 4.0**).
* **Access Protocol:** Open REST API, JSON response, keyless for research/development.
* **Fields Ingested:** Significant wave height ($H_s$ in meters), Wave direction ($\theta_w$ in degrees), Wave period ($T_p$ in seconds), Wind speed at 10m ($u_{10}$ in knots or m/s), Wind direction ($\theta_{wind}$ in degrees), Surface ocean currents ($u_c, v_c$ in m/s).
* **Coverage:** Global oceans at $0.25^\circ$ resolution, hourly forecast up to 168 hours (7 days) and historical hindcast.

### 2.5 Bunker Market Commodity Reference Quotes
* **Provenance:** Platts Global Bunker Assessments, Ship & Bunker, Port of Rotterdam & Maritime and Port Authority of Singapore (MPA).
* **Baseline Reference Date:** Q3/Q4 2026 Price Index.
* **Currency & Units:** United States Dollars per Metric Tonne ($\text{USD}/\text{MT}$, FOB basis).
* **Baselined Market Values:**
  - VLSFO (0.5% S): $\$720.00 / \text{MT}$
  - MGO (0.1% S): $\$1,120.00 / \text{MT}$
  - LNG: $\$920.00 / \text{MT}$
  - Grey Methanol: $\$980.00 / \text{MT}$
  - Bio/e-Methanol: $\$1,650.00 / \text{MT}$
  - Green Ammonia: $\$1,750.00 / \text{MT}$
  - Green Liquid Hydrogen: $\$6,200.00 / \text{MT}$
  - Port Electricity (Shore Power): $\$0.22 / \text{kWh}$
  - Carbon Credit Allowance (EU ETS / IMO Carbon Tax): $\$85.00 / \text{tCO}_2\text{eq}$

---

## 3. Data Integration & Pipeline Flow

```
[Raw Sources]
  ├── Hugging Face FuelCast (Parquet) ──> [Deterministic Preprocessor] ──> [FuelCast Cleaned Cache]
  ├── Open-Meteo REST API (HTTP GET)   ──> [Metocean Ingestion Service] ──> [Voyage Weather Waypoints]
  ├── EMSA Thetis-MRV (CSV/SQL)       ──> [Fleet Calibration Engine]    ──> [Vessel Archetype Baselines]
  └── IMO MEPC.391(81) (JSON Static)  ──> [LCA Emission Registry]       ──> [Emission Calculator]
```
