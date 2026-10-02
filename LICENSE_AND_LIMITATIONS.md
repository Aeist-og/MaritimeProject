# License and Operational Limitations Document
**Project:** SIH26138 — Green Fleet Optimization Platform  
**Document:** Legal Compliance, Data Licensing, and Engineering Boundaries  
**Status:** Approved & Baselined  

---

## 1. Data and Intellectual Property Licensing Audit

| Asset / Source | Upstream Author / Provider | Governing License | Permitted Uses in Project | Explicit Prohibitions & Restrictions |
| :--- | :--- | :--- | :--- | :--- |
| **FuelCast Dataset** | Krohne Digital / arXiv:2510.08217 | **CC BY-NC-ND 4.0** | Non-commercial research, academic benchmarking, algorithmic evaluation. | **NoDerivatives:** No public distribution of modified tables or derived datasets.<br>**NonCommercial:** No commercial sale or commercial SaaS deployment. |
| **Open-Meteo Marine API** | Open-Meteo GmbH | **CC BY 4.0** | Querying real-time and historical metocean weather data with attribution. | Commercial high-frequency scraping without subscription tier. |
| **EU MRV / EMSA Data** | European Maritime Safety Agency | **EU Open Data (PSI)** | Public extraction of fleet operational profiles, EEDI benchmarks, DWT distributions. | Misrepresentation of official European Union regulatory endorsements. |
| **IMO LCA Guidelines** | International Maritime Organization | **Public International Treaty** | Citation and baseline utilization of official Well-to-Wake emission formulas. | Commercial resale of copyrighted IMO publications as standalone documents. |
| **Platform Codebase** | Antigravity SIH2026 Team | **MIT / Apache 2.0** | Full open-source inspection, execution, and technical jury demonstration. | Redistribution without copyright notices. |

---

## 2. Mandatory Engineering Compliance Directives

To maintain strict compliance with the **CC BY-NC-ND 4.0** license of the FuelCast dataset:
1. **Zero Derivative Redistribution:**
   - Under no circumstances shall modified, cleaned, feature-engineered, or re-exported Parquet/CSV files of FuelCast be committed to public Git repositories or hosted on external public cloud buckets.
2. **Deterministic Runtime Ingestion:**
   - Preprocessing must be performed via an automated, local Python pipeline script (`scripts/ingest_fuelcast.py`) that streams or downloads the unmodified raw parquet files directly from Hugging Face (`krohnedigital/FuelCast`) into local, git-ignored cache storage.
3. **Synthetic Test Fixtures for CI/CD:**
   - Automated unit tests and continuous integration pipelines must utilize small, statistically generated synthetic fixtures (`fixtures/synthetic_voyage_sample.parquet`) rather than copyrighted proprietary slices.
4. **Academic Attribution:**
   - All documentation, research reports, and presentation slides must explicitly cite:  
     *Krohne Digital, "FuelCast: Benchmarking Tabular and Temporal Models for Ship Fuel Consumption", arXiv preprint arXiv:2510.08217.*

---

## 3. Physical, Data, and Generalization Limitations

### 3.1 The 3-Vessel Generalization Boundary
The primary empirical dataset (FuelCast) contains telemetry from strictly three vessels:
1. *Poseidon*: Large cruise ship (twin-screw diesel-electric, bulbous bow, high hotel-load ratio).
2. *Triton*: Small expedition cruise ship (diesel-mechanical/electric hybrid).
3. *Ceto*: Offshore platform support vessel (OSV, high dynamic positioning power, bluff hull form).

**Consequence for Fleet Optimization:**
- A pure machine learning model trained solely on these three vessels **cannot accurately predict the fuel consumption of commercial cargo ships** (such as Capesize bulk carriers, VLCC tankers, or Ultra Large Container Vessels).
- Hull form coefficients ($C_b$, $C_p$), propulsion systems (slow-speed 2-stroke diesel vs. medium-speed 4-stroke electric), and operational profiles differ radically.
- **Architectural Remedy:** The platform explicitly splits into:
  - **Empirical ML Tier:** Evaluated and benchmarked exclusively on the 3 FuelCast vessels where high-frequency ground truth exists.
  - **Calibrated Hydrodynamic Tier:** Deployed for cargo fleet scenarios, using established naval architecture equations (Holtrop-Mennen resistance and Admiralty coefficient scaling) calibrated against EU MRV class benchmarks.

### 3.2 Prediction-Time Feature Availability
Many variables recorded in shipboard engine room logbooks cannot be used as inputs for forward-looking dispatch and voyage planning because they are unknown prior to sailing:
- **Prohibited / Leakage Variables:**
  - Instantaneous shaft RPM, shaft torque, and exhaust temperatures (internal states, not known during route planning).
  - Total voyage $\text{CO}_2$ emissions and cumulative fuel meter readings (arithmetic equivalents of the prediction target).
  - Actual sailing hours and exact distance traveled (causes trivial target reconstruction $\text{fuel} \approx \text{rate} \times \text{hours}$).
- **Legitimate Prediction-Time Variables:**
  - Planned speed over ground ($V_{sog}$), planned departure draft/displacement, origin-destination distance, and forecasted metocean conditions ($H_s, \theta_{wave}, V_{wind}, \theta_{wind}$).

### 3.3 Metocean Forecast Horizon & Uncertainty
- Weather forecasts degrade significantly beyond 96–120 hours (4–5 days).
- For voyages exceeding 5 days (e.g. Trans-Pacific or Asia-Europe), route optimization must treat weather beyond Day 5 using seasonal climatological averages rather than deterministic point forecasts.

### 3.4 Commercial Readiness Gate
- The SIH26138 platform is designed as an **academic, research-grade, and decision-support prototype**.
- Transitioning to a commercial vessel dispatch platform requires:
  - Enterprise telemetry connectors (NMEA 0183 / NMEA 2000 / Modbus / MQTT IoT streaming gateways).
  - Commercial weather subscriptions (ECMWF HRES 9km / Spire Weather).
  - Commercial vessel tracking feeds (Spire Maritime / MarineTraffic AIS API).
  - Vessel-specific sea trial speed-power curves and drydocking hull fouling histories.
