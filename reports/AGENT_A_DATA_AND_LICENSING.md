# Agent A: Data and Licensing Audit Report
**Project:** SIH26138 — Quantum-Inspired Fuel Consumption Prediction and Green Fleet Optimization  
**Role:** Data and Licensing Auditor  
**Date:** 2026-10-03  
**Status:** Complete — Decision Ready

---

## 1. Executive Summary

This audit assesses the empirical datasets, regulatory databases, metocean APIs, and maritime tracking sources required for the SIH26138 platform. 

The primary operational dataset identified is **FuelCast** (`krohnedigital/FuelCast`, arXiv:2510.08217). While FuelCast provides clean operational data with automated target-leakage exclusion, it is bounded by two critical realities:
1. **Narrow Scope:** It contains data from only **three ships** (*Poseidon* [large cruise], *Triton* [small cruise], *Ceto* [offshore support vessel]).
2. **Restrictive License:** It is licensed under **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (CC BY-NC-ND 4.0)**. The "NoDerivatives" clause strictly prohibits the public distribution of modified versions or derived data tables, while "NonCommercial" restricts commercial exploitation.

To build a defensible fleet optimization platform, FuelCast must be complemented by:
- **EU MRV / EMSA Thetis-MRV** for multi-vessel fleet distribution baselines (open government data).
- **IMO MEPC.391(81) / FuelEU Maritime** regulatory lifecycle GHG emission factors.
- **Open-Meteo Marine API** / **Copernicus Marine Service (CMEMS)** for real-time and hindcast metocean conditions.
- **Platts / Rotterdam & Singapore Bunker Benchmark Quotes** for empirical fuel price structures.

---

## 2. FuelCast Dataset Audit

### 2.1 Research Provenance & Source
* **Publication:** *"FuelCast: Benchmarking Tabular and Temporal Models for Ship Fuel Consumption"* (arXiv:2510.08217).
* **Repository:** Hugging Face (`krohnedigital/FuelCast`).
* **Format:** Apache Parquet.
* **Vessels Tracked:** 
  1. *Poseidon*: Large modern passenger cruise vessel.
  2. *Triton*: Expedition / small cruise vessel.
  3. *Ceto*: Platform supply / offshore support vessel (OSV).

### 2.2 Schema and Units
FuelCast ingestion normalizes heterogeneous telemetry via a bilingual alias dictionary.
* **Target Variable:** Total daily ship fuel consumption.
  - **Unit:** Metric tonnes per day ($\text{t/day}$).
  - **SI Conversion:** $1 \text{ t/day} = \frac{1000 \text{ kg}}{86,400 \text{ s}} \approx 0.01157407 \text{ kg/s}$.
  - **Scope:** Aggregate fuel burned across main propulsion engines, auxiliary diesel generator engines, and auxiliary boilers. It does not separate hotel electric load from propulsion load, as both contribute to total carbon intensity.
* **Operational Input Features:**
  - Date & Timestamp (`datetime64[ns]`, UTC).
  - Geographical Coordinates (`latitude`, `longitude` in decimal degrees WGS84).
  - Speed Over Ground (`SOG` in knots, $1 \text{ knot} = 0.514444 \text{ m/s}$).
  - Speed Through Water (`STW` in knots, where logged).
  - Heading / Course Over Ground (`COG` in degrees $[0, 360)$).
  - Draft / Displacement proxy (`draft_mean` in meters, where available).
* **Environmental / Metocean Features (ECMWF Reanalysis / Sensor fusion):**
  - Significant wave height ($H_s$ in meters).
  - Wave mean direction ($\theta_w$ in degrees).
  - Wave mean period ($T_m$ in seconds).
  - Wind speed ($V_w$ at 10m height in knots or $\text{m/s}$).
  - Wind direction ($\theta_{wind}$ in degrees).
  - Sea surface temperature ($T_{sea}$ in $^\circ\text{C}$).

### 2.3 Quality, Imputation, and Leakage Prevention
* **Missing Data:** In the published benchmark, missing values account for $\le 0.3\%$ of records and are imputed using training-split feature medians.
* **Filtering:** Records with non-positive fuel consumption ($\le 0 \text{ t/day}$) or zero/negative GPS speed while reported underway are filtered out.
* **Leakage Audit:** The authors explicitly exclude:
  - Total $\text{CO}_2$ emissions (direct scalar multiple of fuel mass).
  - Sea hours and sailing distance for the period (which allow trivial arithmetic estimation: $\text{fuel} \approx \text{rate} \times \text{hours}$).
  - Fuel-per-distance metrics ($\text{t/nmi}$).

### 2.4 License and Legal Constraints
* **License:** **CC BY-NC-ND 4.0**.
* **Permissions:**
  - You may share, copy, and redistribute the material in any medium or format for non-commercial purposes.
  - Appropriate credit must be given.
* **Prohibitions:**
  - **NoDerivatives (ND):** If you remix, transform, or build upon the material, you may **not** distribute the modified material.
  - **NonCommercial (NC):** The material may not be used for commercial purposes.
* **Engineering Mandate:**
  1. Do not commit modified Parquet tables to public repositories.
  2. Implement a local, deterministic preprocessing pipeline that downloads the raw dataset from Hugging Face at runtime or caches it locally in raw form.
  3. Maintain strict academic/research attribution.

---

## 3. Supplementary Data Sources

### 3.1 EU MRV / EMSA Thetis-MRV Database
* **Provenance:** European Maritime Safety Agency (EMSA) & European Commission under Regulation (EU) 2015/757.
* **Data Nature:** Annual vessel emission and energy efficiency reports covering over 12,000 commercial ships operating in the European Economic Area.
* **Variables:** IMO number, ship name, ship type (Container, Bulk carrier, Oil tanker, Ro-Pax, etc.), technical efficiency (EEDI/EIV in $\text{gCO}_2/\text{t}\cdot\text{nmi}$), total fuel consumption by fuel type (Heavy Fuel Oil, Light Fuel Oil, MGO, LNG), total distance traveled, total time spent at sea, average energy efficiency.
* **License:** Open Public Sector Information (EU Open Data Portal).
* **Usability & Role:** Provides ground-truth fleet distributions, realistic capacity figures, and empirical fuel consumption per nautical mile across commercial cargo vessel classes that FuelCast lacks.

### 3.2 IMO Life Cycle GHG Assessment (LCA) Guidelines & FuelEU Maritime
* **Provenance:** 
  - IMO Resolution **MEPC.376(80)** superseded by **MEPC.391(81)** (2024 Guidelines on Life Cycle GHG Intensity of Marine Fuels).
  - European Union **FuelEU Maritime Regulation (EU) 2023/1805**.
* **Accounting Boundary:** Well-to-Wake ($\text{WtW}$) = Well-to-Tank ($\text{WtT}$) + Tank-to-Wake ($\text{TtW}$).
* **Scope of Gases:** $\text{CO}_2$, $\text{CH}_4$ (methane), and $\text{N}_2\text{O}$ (nitrous oxide), expressed in $\text{gCO}_2\text{eq}/\text{MJ}$ and $\text{gGHG}/\text{gFuel}$.
* **Standard Emission Factors Table:**

| Fuel Type | Pathway | Lower Heating Value (LHV) [MJ/g] | WtT Factor [gCO₂eq/MJ] | TtW Factor [gCO₂eq/MJ] | WtW Total [gCO₂eq/MJ] | WtW Carbon Factor [gCO₂eq / gFuel] | Methane Slip / Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **VLSFO** | Conventional Fossil | 0.0410 | 13.5 | 77.9 | 91.4 | 3.747 | Negligible slip |
| **MGO / LSMGO** | Conventional Fossil | 0.0427 | 14.4 | 76.5 | 90.9 | 3.881 | Negligible slip |
| **LNG** | Fossil (Otto Medium Speed) | 0.0491 | 18.5 | 57.5 + slip | 88.5 | 4.345 | 3.1% methane slip ($C_{slip} = 0.031$) |
| **LNG** | Fossil (Diesel 2-stroke) | 0.0491 | 18.5 | 56.1 | 74.6 | 3.663 | Low slip ($0.2\%$) |
| **Methanol** | Fossil (Natural Gas) | 0.0199 | 31.0 | 69.0 | 100.0 | 1.990 | Upstream gas reforming |
| **Bio-Methanol** | Sustainable Biomass | 0.0199 | 15.0 | 0.0 (biogenic) | 15.0 | 0.299 | Certified RED II pathway |
| **e-Methanol** | Green e-Fuel (PtX) | 0.0199 | 8.0 | 0.0 (neutral) | 8.0 | 0.159 | Renewable H2 + DAC CO2 |
| **Ammonia** | Fossil (Grey / Haber-Bosch)| 0.0186 | 130.0 | 0.0 | 130.0 | 2.418 | Highly energy-intensive Haber-Bosch |
| **Green Ammonia**| Renewable PtA | 0.0186 | 10.0 | 0.0 | 10.0 | 0.186 | Electrolysis + N2 separation |
| **Liquid H2** | Fossil (Grey SMR) | 0.1200 | 125.0 | 0.0 | 125.0 | 15.000 | Steam Methane Reforming |
| **Green H2** | Electrolysis (Wind/Solar) | 0.1200 | 9.0 | 0.0 | 9.0 | 1.080 | Grid/RE carbon footprint |
| **Shore Power** | EU Average Grid | — | 75.0 gCO₂eq/kWh | 0.0 (at berth) | 75.0 g/kWh | Cold Ironing (0.075 kg/kWh) |
| **Shore Power** | 100% Renewable Dedicated| — | 5.0 gCO₂eq/kWh | 0.0 (at berth) | 5.0 g/kWh | Green berth electricity |

* **License:** Public international treaty / EU official gazette regulations. Usable without restriction with proper statutory citation.

### 3.3 Bunker Fuel Prices Benchmark
* **Provenance:** Global bunker index composite (Platts, Ship & Bunker, Rotterdam and Singapore price benchmarks as of Q3/Q4 2026).
* **Reference Pricing Matrix (USD per metric tonne, FOB):**
  - **VLSFO (0.5% S):** $720.00 / \text{MT}$
  - **MGO (0.1% S):** $1,120.00 / \text{MT}$
  - **LNG:** $920.00 / \text{MT}$
  - **Bio-Methanol / Grey Methanol:** $980.00 / \text{MT}$ (Grey) | $1,650.00 / \text{MT}$ (Green e-Methanol)
  - **Green Ammonia:** $1,750.00 / \text{MT}$
  - **Green Hydrogen (Liquid):** $6,200.00 / \text{MT}$ ($6.20 / \text{kg}$)
  - **Shore Power (Industrial Port Electricity):** $\$0.22 / \text{kWh}$ ($\$220.00 / \text{MWh}$)
  - **Carbon Cost Penalty (EU ETS Allowance Proxy):** $\$85.00 / \text{tCO}_2\text{eq}$

### 3.4 Metocean Services: Open-Meteo & Copernicus Marine
* **Copernicus Marine Service (CMEMS):** Global ocean physics analysis and forecast (`GLOBAL_ANALYSISFORECAST_PHY_001_024`), wave analysis (`GLOBAL_ANALYSISFORECAST_WAV_001_027`). Free registration required; token-based API.
* **Open-Meteo Marine API:** Open-access, keyless REST API providing hourly significant wave height ($H_s$), wave direction, wave period, ocean currents, and 10m wind. High uptime, zero barrier to automated integration in automated tests and demo environments.
* **Terms of Service:** Open-Meteo is free for non-commercial and development usage with attribution (CC BY 4.0).

### 3.5 Vessel Telemetry & AIS Tracking
* **Available Public Feeds:**
  - NOAA Coastal AIS (US waters, free historical downloads).
  - Danish Maritime Authority (European waters, free public archives).
  - AISHub (volunteer exchange; requires contributing feed or restricted API).
* **Limitation:** Global commercial real-time AIS streams (Spire, MarineTraffic) are paywalled and cannot be included out-of-the-box. The platform must operate with a clean abstraction layer: capable of ingesting recorded AIS voyages or synthesized operational voyage waypoints without depending on a live paid subscription.

---

## 4. Prediction-Time Variable Availability Audit

A major hazard in maritime machine learning is training on variables that cannot be known in advance when making routing or dispatch decisions.

| Variable Name | Unit | Source in Training | Available at Prediction Time? | Mitigation / Fallback Strategy |
| :--- | :--- | :--- | :--- | :--- |
| Planned Speed (SOG) | knots | Telemetry / Noon Report | **YES** | Decision variable in optimization |
| Planned Heading / COG | degrees | GPS sensor | **YES** | Calculated from route waypoints ($\text{Great Circle}$) |
| Planned Cargo Load / Draft | tonnes / m | Departure cargo manifest | **YES** | Input parameter from booking system |
| Wave Height ($H_s$) | meters | ECMWF Reanalysis / sensor | **YES (Forecast)** | Open-Meteo / Copernicus 72h-120h forecast |
| Wave Period ($T_m$) | seconds | Sensor / Hindcast | **YES (Forecast)** | Marine weather forecast model |
| Wave Direction ($\theta_w$) | degrees | Sensor / Hindcast | **YES (Forecast)** | Marine weather forecast model |
| Wind Speed ($V_w$) | m/s | Anemometer | **YES (Forecast)** | Marine weather forecast model |
| Wind Direction ($\theta_{wind}$) | degrees | Anemometer | **YES (Forecast)** | Marine weather forecast model |
| Ocean Current Velocity | m/s | ADCP sensor / model | **YES (Forecast)** | CMEMS / Open-Meteo ocean model |
| Instantaneous Shaft RPM | RPM | Engine room sensor | **NO** | Exclude from high-level dispatch model |
| Instantaneous Torque | kNm | Torsion meter | **NO** | Exclude from high-level dispatch model |
| Exhaust Gas Temperature | $^\circ\text{C}$ | Cylinder thermocouples | **NO** | Exclude from high-level dispatch model |
| Total Voyage CO2 | tonnes | Mass flow meter | **NO (Target Leakage)** | Exclude unconditionally |
| Sea Hours Underway | hours | Bridge logbook | **NO (Target Leakage)** | Derived from distance / speed |

---

## 5. Auditor Recommendations for Lead Orchestrator
1. **Model Scope:** Bounded honestly. Do not claim FuelCast models predict performance for an 18,000 TEU container ship. Calibrate cargo fleet vessels using EU MRV technical parameters and naval architecture empirical power-speed laws (Holtrop-Mennen / Admiralty coefficient).
2. **License Compliance:** Never package or publish transformed FuelCast parquets. Download directly from Hugging Face via standard scripts or provide automated synthetic fixtures for automated offline CI testing.
3. **Traceability:** Maintain explicit metadata tags on all data structures distinguishing `MEASURED_TELEMETRY`, `REGULATORY_CONSTANT`, `MARKET_BENCHMARK`, and `METOCEAN_FORECAST`.
