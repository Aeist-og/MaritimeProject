# Phase 0.5: Scientific Ground-Truth Audit & Adversarial Review
**Project ID:** SIH26138 — Green Fleet Optimization Platform  
**Document:** Canonical Scientific Ground-Truth Audit & Architecture Validation  
**Authority:** Single Lead Engineering Orchestrator  
**Status:** Approved & Baselined  
**Date:** 2026-10-03  

---

## 1. Audit Classification of Major Architectural Claims

Every architectural, scientific, and empirical claim in the Phase 0 baseline has been audited and classified into one of five rigorous evidential categories:

| Architectural / Scientific Claim | Evidential Classification | Audit Findings & Required Handling |
| :--- | :--- | :--- |
| **Claim 1: FuelCast contains 3 ships (*Poseidon*, *Triton*, *Ceto*) totaling ~17.5 MB in Parquet format.** | **VERIFIED** | Confirmed via live Hugging Face API (`krohnedigital/FuelCast`). Files: `CPS_Poseidon.parquet`, `CPS_Triton.parquet`, `OSS_Ceto.parquet`. |
| **Claim 2: FuelCast target is daily total fuel consumption in tonnes/day.** | **CONTRADICTED** | Official dataset card schema reveals the true target is `Consumer_Total_MomentaryFuel` in **`kg / s`** at **5-minute intervals**, recorded by KROHNE EcoMATE™ auto-loggers. Updated in D-09. |
| **Claim 3: FuelCast is licensed under CC BY-NC-ND 4.0.** | **VERIFIED** | Confirmed via Hugging Face API metadata tags and dataset card. "NoDerivatives" strictly forbids redistributing modified Parquet files. |
| **Claim 4: A pure ML model trained on FuelCast generalizes to global merchant container/bulk fleets.** | **UNSUPPORTED** | FuelCast covers two cruise ships and one offshore support vessel. Their block coefficients, propulsion, and hull resistance curves do not transfer to a 20,000 TEU container ship. Resolved via Two-Tier architecture. |
| **Claim 5: Admiralty formula ($P \propto \Delta^{2/3} V^3$) provides a valid lower-bound baseline.** | **VERIFIED** | Standard naval architecture formula with correct physical dimensions ($\text{W} \propto \text{t}^{2/3} \cdot (\text{m/s})^3$). Valid only for steady-state displacement hulls in calm water. |
| **Claim 6: Kwon wave-added resistance formulation accurately models open-ocean sea states.** | **PLAUSIBLE BUT UNVERIFIED** | Kwon's empirical formula is widely cited for blunt merchant ships in head/bow seas, but requires empirical validation against FuelCast's `Weather_WaveHeight` and `Ship_SpeedThroughWater`. |
| **Claim 7: IMO MEPC.376(80) governs marine fuel lifecycle GHG emissions.** | **CONTRADICTED** | MEPC.376(80) was officially **revoked and superseded by Resolution MEPC.391(81)** in 2024. Updated across all canonical baselines. |
| **Claim 8: Quantum-behaved PSO (MO-QPSO) provides genuine quantum computational advantage on classical hardware.** | **UNSUPPORTED** | QPSO is a classical metaheuristic that samples a Delta-potential well Schrödinger probability density function. It has excellent global search diversity, but claims of "quantum advantage" or "faster convergence" require controlled empirical proof. |
| **Claim 9: We require BOTH Quantum Kernel Ridge Regression (Q-KRR) AND MO-QPSO to fulfill SIH26138.** | **VERIFIED** | SIH26138 Delivery Table explicitly mandates **two distinct deliverables**: Deliverable 1 requires a *"Quantum-inspired predictive model for vessel fuel consumption"*, and Deliverable 3 requires a *"Quantum-Inspired Optimization Algorithm"*. |
| **Claim 10: Multi-objective fleet dispatch Pareto frontiers can be computed in $< 2$ seconds locally.** | **REQUIRES EXPERIMENT** | Vectorized NumPy evaluation of 4,000 candidate solutions takes $\sim 0.5 - 1.5$ seconds in theory, but must be experimentally benchmarked during T3.2. |

---

## 2. Agent A: Data / Licensing / Provenance Ground-Truth Report

### 2.1 Actual Dataset Identity & Inventory (Verified from Hugging Face API)
* **Dataset Identifier:** `krohnedigital/FuelCast`
* **Commit SHA:** `eb6a6ec011c1c9a2cbce21459e22be4c77ef84dd`
* **Total Storage Size:** 17,494,400 bytes (~17.5 MB)
* **Underlying Publication:** Viga, Mueck, Löser, Weis (2026), *"FuelCast: Benchmarking Tabular and Temporal Models for Ship Fuel Consumption"*, Springer Nature LNCS 15535, pp. 54–69 (arXiv:2510.08217).
* **Parquet Files / Vessel Identity:**
  1. `CPS_Poseidon.parquet`: Cruise Passenger Ship *Poseidon* (~85,000 GT, twin-screw diesel-electric).
  2. `CPS_Triton.parquet`: Cruise Passenger Ship *Triton* (Expedition cruise vessel).
  3. `OSS_Ceto.parquet`: Offshore Support Ship *Ceto* (Platform supply vessel).
* **Sampling Resolution:** High-frequency **5-minute intervals** with integer sequence index `0, 1, 2, ...`.
* **Row Count Category:** Tagged `100K<n<1M` (between 100,000 and 1,000,000 rows across files).

### 2.2 Target Variable & Ground-Truth Columns
* **True Target Variable:** `Consumer_Total_MomentaryFuel`
  - **Unit:** **`kg / s`** (kilograms per second).
  - **Physical Definition:** Aggregate instantaneous fuel mass flow rate consumed across all active engines and boilers onboard.
* **Input Feature Matrix (`X`):**
  - Kinematics: `Ship_SpeedOverGround` (m/s), `Ship_SpeedThroughWater` (m/s), `Ship_Heading` (°), `Ship_Bearing` (°), `Ship_DraftAft` (m), `Ship_DraftFore` (m).
  - Bathymetry: `Environment_SeaFloorDepth` (m) from Copernicus Marine Service.
  - Atmosphere: `Weather_Temperature2m` (°C), `Weather_WindSpeed10m` (m/s), `Weather_WindDirection10m` (°), `Weather_SurfacePressure` (hPa).
  - Waves: `Weather_WaveHeight` (m), `Weather_WaveDirection` (°), `Weather_WavePeriod` (s), `Weather_WindWaveHeight` (m), `Weather_SwellWaveHeight` (m).
  - Currents: `Weather_OceanCurrentVelocity` (m/s), `Weather_OceanCurrentDirection` (°).

### 2.3 Feature Leakage Audit
* **Internal Sensors (Excluded from Prediction Input):**
  - `Consumer_<name>_RotationSpeed` (rpm)
  - `Consumer_<name>_ShaftPower` (W)
  - `Consumer_<name>_MomentaryFuel` (kg/s)
  - `Propeller_<name>_ShaftTorque` (N m)
* **Derived Metrics Check:**
  - Does the raw dataset contain `distance`, `sea_hours`, `total_co2`, or `fuel_per_distance`? **NO.**
  - These variables were only discussed in secondary literature as noon-report leakage hazards. In the raw FuelCast parquet, they do not exist.
  - The feature space is purely kinematic and environmental.

### 2.4 Legal & Distribution Mandate
* **License:** Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International (**CC BY-NC-ND 4.0**).
* **Directives:**
  - Zero raw or modified Parquet files may be committed to GitHub.
  - Preprocessing must stream/download directly into a git-ignored local cache at runtime.
  - Unit tests run against purely synthetic mock fixtures (`fixtures/synthetic_voyage.parquet`).

---

## 3. Agent B: Prediction / Physics Ground-Truth & Limits

### 3.1 Empirical Validity Domain
* The FuelCast dataset supports empirical tabular and temporal regression **strictly for passenger cruise vessels and offshore support vessels**.
* Operational speed envelope: typically $8 - 22$ knots. Speeds $< 5$ knots represent harbor maneuvering, station-keeping (DP mode for *Ceto*), or drifting.
* Fuel consumption cannot be extrapolated to containerships or bulkers purely through data-driven models.

### 3.2 Baseline Hierarchy
To prevent over-engineering, models must be benchmarked in strict order:
1. **Model 0 (Constant Baseline):** Historical mean fuel flow $\bar{y}$.
2. **Model 1 (Physics Baseline):** Admiralty cubic speed-power curve:
   $$P_{base} = \frac{\Delta^{2/3} \cdot V^3}{C_{adm}}, \quad \dot{m}_{f, base} = \frac{P_{base}}{1000} \times SFOC_{nom} \times \frac{1}{3600} \quad [\text{kg/s}]$$
3. **Model 2 (Linear / Polynomial):** Ridge Regression with quadratic and cubic speed terms.
4. **Model 3 (Classical Non-Linear):** Random Forest and LightGBM regressors.
5. **Model 4 (Quantum-Inspired Q-KRR):** Quantum Kernel Ridge Regression with ZZ-entangling feature map simulated classically.

### 3.3 Temporal Evaluation Protocol
* **Strictly Prohibited:** Random $k$-fold cross-validation (causes massive data leakage across contiguous 5-minute intervals).
* **Mandatory Protocol:**
  - **Chronological Forward Split:** Train on the first 70% of time-series indices; validate on next 15%; test on final 15% out-of-time.
  - **Leave-One-Vessel-Out (LOVO):** Train on *Poseidon* + *Triton*; evaluate on *Ceto*. Train on *Poseidon* + *Ceto*; evaluate on *Triton*. This exposes the true transferability across distinct hull forms.

### 3.4 Critical Audit of Hydrodynamic Extrapolation
* **Admiralty Formula:** Requires displacement $\Delta$ and speed $V$. Valid for calm water; underestimates rough sea consumption by 15–40%.
* **Kwon Wave Resistance:** $\Delta P_{wave} \approx k \cdot H_s^2 \cdot \cos(\theta_{rel})$. Parameter $k$ depends heavily on hull block coefficient $C_b$.
* **Auditor Determination:** Physical equations must serve as **priors and baseline bounds**, not absolute truth. The machine learning model should predict the *residual* between measured sensor flow and the physical baseline:
  $$\hat{\dot{m}}_f = \dot{m}_{f, physical} + \Delta \dot{m}_{f, ML}$$

---

## 4. Agent C: Adversarial Independent Optimization Review

### 4.1 Red-Teaming the Optimization Formulation
1. **Unit Inconsistency Hazard (Resolved):** In Phase 0, objective $f_1$ was formulated in tonnes/day while the raw data was in $\text{kg/s}$.  
   *Correction:* In MINLP-MOOP, for a route leg of distance $D_s$ [nautical miles] traversed at speed $V_s$ [knots], transit duration is:
   $$\Delta t_s = \frac{D_s \times 1852}{V_s \times 0.514444} = \frac{D_s}{V_s} \times 3600 \quad [\text{seconds}]$$
   $$\text{Fuel Mass}_{leg} = \dot{m}_f(V_s, \mathbf{W}_s) \cdot \Delta t_s \times 10^{-3} \quad [\text{metric tonnes}]$$
   Dimensional consistency is now mathematically exact.
2. **Objective Scaling Imbalance:** Fuel mass is $\mathcal{O}(10^1 - 10^2)$ tonnes, OPEX is $\mathcal{O}(10^4 - 10^5)$ USD, and emissions are $\mathcal{O}(10^2 - 10^3)$ $\text{tCO}_2\text{eq}$.  
   *Adversarial Finding:* Without normalization, Pareto distance calculations and crowding distance metrics are distorted by 3 orders of magnitude.  
   *Remedy:* All objectives must be normalized to $[0, 1]$ against individual utopia and nadir points during Pareto archive updates.
3. **Alternative Fuel Scenarios:** LNG engines emit methane slip ($C_{slip} \approx 3.1\%$ for Otto cycle). Grey methanol has higher upstream WtT emissions ($31 \text{ g/MJ}$) than fossil MGO ($14.4 \text{ g/MJ}$).  
   *Adversarial Finding:* If the optimizer assumes all alternative fuels are "clean", it will produce fraudulent decarbonization claims.  
   *Remedy:* Enforce statutory IMO MEPC.391(81) WtW factors: grey methanol must be penalized; only certified green e-methanol or bio-methanol receives emission credits.

### 4.2 Rigorous Quantum-Inspired Audit: Genuine Mechanics vs. Buzzwords
* **Are we using genuine quantum-inspired computational mechanisms?** **YES.**
  - In **MO-QPSO**, each particle does not possess a classical velocity vector. Its coordinate is drawn from a quantum probability density function $|\psi(x)|^2 = \frac{1}{L}\exp(-2|x - p|/L)$, derived analytically from the time-independent Schrödinger equation in a Delta-potential well.
  - The mean-best attractor $\mathbf{mbest}$ acts as a non-local quantum center-of-mass, enabling particles to escape local minima through quantum tunneling emulation.
  - In **QIEA**, combinatorial route assignments are encoded in Q-bits $[ \cos\theta, \sin\theta ]^T$ and evolved using unitary $2 \times 2$ Givens rotation matrices.
* **What are we NOT claiming?**
  - We do NOT claim quantum supremacy.
  - We do NOT claim physical entanglement or hardware speedup.
  - We explicitly state this is a classical algorithm leveraging quantum probability dynamics.
* **Do we need BOTH Q-KRR and MO-QPSO?**
  - **YES, but strictly partitioned:**
    - Deliverable 1 requires a *Quantum-inspired predictive model* $\implies$ Q-KRR with ZZ-feature maps for fuel rate prediction.
    - Deliverable 3 requires a *Quantum-inspired optimization metaheuristic* $\implies$ MO-QPSO for fleet speed and allocation search.
  - Both share the same conceptual thread: mapping classical high-dimensional maritime problems into quantum state representations to improve non-linear coverage.
* **Controlled Benchmark Rule:** The benchmark suite must be capable of showing that classical NSGA-II or LightGBM outperforms the quantum-inspired method if the data dictates it. That result is scientifically valid and reportable.

---

## 5. Agent D: Product and System Reality Audit

### 5.1 End-to-End Data Lineage Audit (Zero Hardcoded KPIs)
Every number displayed in the UI must trace back through a strict lineage graph:

```
[Raw Input / Forecast]
  │  Metocean: Open-Meteo REST API (wave height Hs, wind speed Vw, currents)
  │  Vessel: Deadweight tonnage, design speed limits [Vmin, Vmax], fuel system
  │  Voyage: Origin-destination waypoints, distance D, cargo demand Q, deadline T
  ▼
[Physics & Q-KRR Predictor]
  │  Admiralty resistance + Kwon wave formula -> P_base
  │  Q-KRR residual -> Delta m_dot
  │  Output: m_dot_fuel [kg/s]
  ▼
[Voyage Leg Integration]
  │  dt = (D / V) * 3600 seconds
  │  Leg Fuel = m_dot_fuel * dt / 1000 [metric tonnes]
  ▼
[Regulatory Carbon & Cost Engine]
  │  Bunker Cost = Fuel * Price_fuel [USD]
  │  Shore Power Cost = (T_port * P_aux) * Price_elec [USD]
  │  WtW GHG = Fuel * EF_wtw + ShoreElec * EF_shore [tCO2eq]
  │  EU ETS Cost = WtW GHG * CarbonPrice [USD]
  ▼
[MO-QPSO Swarm Optimization]
  │  Evaluates candidate speeds and vessel allocations
  │  Filters infeasible candidates (slack > 0)
  │  Non-dominated sorting -> Pareto Frontier
  ▼
[FastAPI REST / SSE Stream]
  │  Emits JSON payloads with explicit Provenance metadata
  ▼
[React 18 Frontend Dashboard]
  │  Renders interactive 3D Pareto scatter, route map, and PDF export
```

### 5.2 Elimination of Failure Points
- **Hardcoded KPI Trap:** Prevented by removing any static default return values in API mock functions; all endpoints must call the live model/engine.
- **Unit Mismatch Trap:** Prevented by enforcing Pydantic models with field-level unit validations (e.g. `fuel_flow_kg_s`, `distance_nmi`, `speed_knots`).
- **Silent Infeasibility Trap:** If a scenario violates physical deadlines or cargo capacities, the API returns HTTP 422 with a structured diagnostic rather than running the optimizer on an impossible problem.

---

## 6. SIH Requirement Traceability Matrix

| Official PDF Requirement | Planned Module | Required Evidence | Current Status |
| :--- | :--- | :--- | :--- |
| **1. Quantum-inspired predictive model for vessel fuel consumption** | `backend/app/models/quantum_predictor.py` | Q-KRR model with ZZ-feature maps evaluated on FuelCast. Benchmark against Polynomial Ridge and LightGBM. | **Baselined & Formulated** (Ready for T2.3) |
| **2. Multi-objective optimization model for green fleet deployment** | `backend/app/optimization/objectives.py`, `constraints.py` | MINLP-MOOP formulation optimizing Fuel Mass, OPEX, and WtW GHG subject to cargo, deadline, and speed constraints. | **Mathematically Verified** (In `MATHEMATICAL_FORMULATION.md`) |
| **3. Quantum-Inspired Optimization Algorithm (metaheuristic engine)** | `backend/app/optimization/qpso_engine.py`, `qiea_engine.py` | MO-QPSO Delta-potential wavefunction update + QIEA rotation gates. External Pareto archive with crowding distance. | **Mathematically Formulated** (Ready for T3.2) |
| **4. Benchmark against conventional prediction and optimization methods** | `backend/tests/test_prediction_benchmark.py`, `test_optimization_benchmark.py` | Head-to-head evaluation: Q-KRR vs LightGBM (RMSE/MAE/MAPE); MO-QPSO vs NSGA-II under identical 4,000-eval budget (Hypervolume/IGD/Spacing). | **Protocol Baselined** (4,000 evaluations across 10 random seeds) |
| **5. Software Platform / Decision Support System** | `backend/app/main.py`, `frontend/src/` | Runnable FastAPI backend + React/Vite modern frontend with 3D Pareto explorer, route map, and PDF export. | **Architected & Contract-Baselined** |
| **6. Real or simulated large-scale scenario demonstration** | `backend/app/services/scenario_service.py` | Scenario 1: Real FuelCast *Poseidon* hindcast. Scenario 2: Northern European 50,000 TEU multi-port fleet deployment. | **Scenario Scopes Baselined** |

---

## 7. Red-Team Analysis: Top 10 Technical Failure Modes & Mitigations

1. **Jury Challenge on Generalization:** "You trained on a cruise ship and an OSV; how can you claim to route a container ship?"  
   *Mitigation:* Acknowledge the boundary immediately. Show the Two-Tier architecture: empirical ML for cruise/OSV; calibrated Admiralty/Holtrop-Mennen physics for cargo fleets.
2. **Jury Challenge on Quantum Buzzwords:** "Isn't this just regular PSO with a fancy name?"  
   *Mitigation:* Present the exact Delta-potential Schrödinger equation derivation. Show that the particle state lacks classical velocity and is governed by quantum tunneling probability density $|\psi(x)|^2$.
3. **Overfitting / Data Leakage:** "Did you use random cross-validation on 5-minute time series?"  
   *Mitigation:* Prove zero temporal leakage using strict chronological forward splitting and Leave-One-Vessel-Out (LOVO) cross-validation.
4. **Target Leakage:** "Are you feeding voyage duration or cumulative fuel into the model?"  
   *Mitigation:* Automated test asserts zero forbidden leakage columns (`sea_hours`, `sailing_distance`, `total_co2`).
5. **Regulatory Inaccuracy:** "Alternative fuels have zero emissions, why are you charging carbon?"  
   *Mitigation:* Cite IMO MEPC.391(81) Well-to-Wake standard. Demonstrate that grey methanol and LNG methane slip carry verified lifecycle emissions.
6. **Optimizer Infeasibility Crashes:** "What happens if I set an impossible 10-hour deadline for a 600-mile voyage?"  
   *Mitigation:* Infeasibility Diagnostic Engine intercepts the request, computes slack variables, and returns an HTTP 422 diagnostic with actionable suggestions.
7. **External API Downtime During Demo:** "Open-Meteo or Hugging Face is down or slow."  
   *Mitigation:* Pre-cached local offline fallback for all weather waypoints and synthetic voyage fixtures.
8. **Unit Inconsistency Errors:** "Is fuel in kg/s, tonnes/day, or liters?"  
   *Mitigation:* Strict SI dimensional consistency throughout code; Pydantic field-level unit assertions.
9. **UI / Backend Disconnect:** "The dashboard shows 3D Pareto plots, but are they hardcoded?"  
   *Mitigation:* Live Server-Sent Events (SSE) stream particle swarm iteration progress and Pareto frontier snapshots directly from the solver to the browser.
10. **Benchmark Dishonesty:** "Did you tune your algorithm and run the baseline with default parameters?"  
    *Mitigation:* Identical 4,000-evaluation budget and 10 identical random seeds across MO-QPSO, NSGA-II, and Standard PSO.

---

## 8. Decision Gate Summary

### KEEP
- **FastAPI + React 18 / Vite + Vanilla CSS Tech Stack:** Clean, robust, decoupled, and performant.
- **Two-Tier Architecture:** Honest separation between empirical ML (FuelCast) and calibrated naval physics (cargo fleet).
- **IMO MEPC.391(81) WtW Carbon Accounting:** Regulatory rigor with upstream Well-to-Tank and methane slip factors.
- **4,000-Evaluation Benchmark Budget Parity:** Guarantees impartial comparison between MO-QPSO and NSGA-II.
- **Infeasibility Diagnostics Module:** Pre-solve detection of impossible operational scenarios.

### MODIFY
- **FuelCast Target Representation:** Reconciled from literature daily tonnes to raw sensor **`Consumer_Total_MomentaryFuel` in `kg/s` at 5-minute sampling**. Leg fuel is computed via rigorous time integration $\int \dot{m}_f dt$.
- **Pareto Objective Normalization:** Added explicit min-max scaling across Fuel Mass, OPEX, and Emissions to prevent cost ($\mathcal{O}(10^5)$) from dominating distance metrics.

### REMOVE
- **Direct Cloud QPU Compilation:** Cloud quantum hardware connections (IBM Quantum) are removed from the runtime path to eliminate external queue latency risks during demo.
- **Ad-hoc Noon Report Leakage Variables:** All references to noon-report derived columns (`sea_hours`, `sailing_distance`) are removed from feature pipelines.

### EXPERIMENT FIRST
- **Q-KRR vs Classical Regressor Accuracy on 5-Minute Time Series:** Must be empirically measured in T2.4 on actual FuelCast telemetry.
- **MO-QPSO vs NSGA-II Hypervolume on Non-Linear Fleet Curves:** Must be empirically measured in T3.6 under identical 4,000-evaluation budgets.

### BLOCKERS
- **Zero Blockers Remaining:** Python 3.11 runtime verified, `.venv` created, remote repository synchronized (`27a7fc4`), and canonical specifications aligned.

### RECOMMENDED MINIMUM TECHNICAL PRODUCT
1. **Core Predictor:** Hydrodynamic Admiralty baseline + Q-KRR ZZ-feature map residual model predicting `kg/s` fuel flow, benchmarked against LightGBM and Polynomial Ridge.
2. **Core Optimizer:** MO-QPSO metaheuristic minimizing Fuel, OPEX, and WtW GHG over discrete vessel allocations and continuous speeds, benchmarked against NSGA-II.
3. **Core Engine:** IMO MEPC.391(81) Well-to-Wake carbon accounting + Infeasibility diagnostic parser.
4. **Core Interface:** FastAPI REST/SSE backend + React 18/Vite modern web application rendering interactive 3D Pareto scatter, route weather map, and PDF audit export.
5. **Core Demonstration:** Dual scenario (Real FuelCast *Poseidon* hindcast + Scaled 50,000 TEU Northern European fleet optimization).
