# Project Charter: Quantum-Inspired Fuel Consumption Prediction and Green Fleet Optimization
**Project ID:** SIH26138  
**Document:** Canonical Project Charter & Requirements Baseline  
**Authority:** Lead Engineering Orchestrator  
**Status:** Approved & Canonical  
**Version:** 1.0.0  
**Last Updated:** 2026-10-03  

---

## 1. Project Mission & Grounding

The objective of SIH26138 is to develop a scientifically defensible, verifiable, and runnable software platform for **Quantum-Inspired Fuel Consumption Prediction and Green Fleet Optimization**, strictly implementing the official requirements set out in `SIH26138.pdf`.

This project rejects:
- Static dashboards with hardcoded mock numbers.
- Unsubstantiated claims of "quantum supremacy" or "quantum advantage" on classical hardware.
- Conventional optimizers deceptively rebranded with quantum buzzwords.
- Data-leakage-driven machine learning models ($R^2 > 0.99$ achieved via voyage duration or cumulative fuel meters).
- Unrealistic claims that a model trained on 3 vessels generalizes to the entire global merchant fleet without physical grounding.

The platform combines **physics-informed hydrodynamic resistance models**, **classically simulated quantum-inspired algorithms (Q-KRR, MO-QPSO, QIEA)**, **IMO MEPC.391(81) Well-to-Wake regulatory carbon accounting**, and a **modern decision-support web interface**.

---

## 2. Mandatory Deliverables & Acceptance Criteria

Derived verbatim from the official SIH26138 PDF Delivery Table:

### Deliverable 1: Fuel Consumption Prediction Model
* **Description:** Quantum-inspired predictive model for vessel fuel consumption across operational conditions.
* **Key Components / Metrics:** Input features (speed, load, weather, vessel type), prediction accuracy, statistical evaluation models.
* **Acceptance Criteria:**
  1. Fuel mass flow rate expressed in $\text{kg/s}$ and daily consumption in $\text{t/day}$ with exact SI dimensional consistency ($1 \text{ t/day} = \frac{1000}{86400} \text{ kg/s} \approx 0.011574 \text{ kg/s}$).
  2. Integration of a Physics-Informed baseline (Admiralty cubic resistance law + Kwon wave added resistance).
  3. Implementation of a Quantum-Inspired model (Quantum Kernel Ridge Regression with ZZ-feature map or Chebyshev quantum map simulated classically).
  4. Rigorous leakage-safe validation: zero reliance on `sea_hours`, `sailing_distance`, `total_co2`, or cumulative flow meters.
  5. Chronological forward validation (70/15/15 time split) and Leave-One-Vessel-Out Cross-Validation (LOVO-CV).
  6. Controlled benchmark against classical baselines (Polynomial Ridge, Random Forest, LightGBM) reporting measured RMSE, MAE, MAPE, $R^2$, and inference latency.

### Deliverable 2: Mathematical Optimization Formulation
* **Description:** Multi-objective optimization model for green fleet deployment.
* **Key Components / Metrics:** Decision variables (vessel mix, capacity, speed, fuel type), Objectives ($\min$ fuel, $\min$ emissions, $\min$ cost), Constraints (cargo demand, schedule, emission limits).
* **Acceptance Criteria:**
  1. Formal MINLP-MOOP specification with explicit sets, parameters, and decision variables.
  2. Tri-objective function: $f_1$ (Fuel/Energy consumption), $f_2$ (OPEX: bunker costs, shore electricity, EU ETS carbon tax), $f_3$ (Lifecycle Well-to-Wake GHG emissions).
  3. Physical constraints: cargo demand fulfillment, single vessel assignment, arrival time deadlines, speed bounds $[V_{min}, V_{max}]$, engine fuel compatibility, port shore-power availability.
  4. Infeasibility diagnostics module: deterministic calculation of slack variables and actionable human-readable explanations when scenarios have no mathematically admissible solution.

### Deliverable 3: Quantum-Inspired Optimization Algorithm
* **Description:** Core metaheuristic engine with quantum encoding and quantum update mechanisms.
* **Key Components / Metrics:** Quantum optimization or equivalent, encoding scheme for fleet decisions, quantum update mechanisms.
* **Acceptance Criteria:**
  1. Multi-Objective Quantum-behaved Particle Swarm Optimization (MO-QPSO) based on the Delta-potential well Schrödinger wavefunction.
  2. Quantum-Inspired Evolutionary Algorithm (QIEA) with Q-bit probability amplitudes and quantum rotation gate updates for discrete vessel allocation.
  3. Dynamic Contraction-Expansion (CE) scheduling parameter $\beta(t)$.
  4. Elitist non-dominated Pareto archive with crowding-distance leader selection.
  5. Controlled benchmark against classical Multi-Objective Genetic Algorithm (NSGA-II) and Standard PSO under identical evaluation budgets (e.g. 4,000 evaluations across 10 random seeds), reporting Hypervolume (HV), Inverted Generational Distance (IGD), Spacing ($S$), and convergence latency.

### Deliverable 4: Software Platform / Decision Support System
* **Description:** End-to-end implementable and runnable software system.
* **Key Components / Metrics:** User interface or API, scenario simulation, visualization of fleet allocation and emission profiles, report generation.
* **Acceptance Criteria:**
  1. FastAPI Python scientific backend with Pydantic v2 data validation and Server-Sent Events (SSE) streaming for real-time optimization iteration progress.
  2. Modern web frontend (Vite + React + Vanilla CSS) featuring responsive dark mode, glassmorphism, 3D/2D interactive Pareto frontier, route map with weather vectors, and vessel fleet management cards.
  3. Interactive Infeasibility Alert Modal displaying explicit numerical constraint violations and remediation advice.
  4. Audit-grade report export (PDF/JSON) containing input parameters, equations, convergence curves, and comparative emission reductions.
  5. Provenance tags attached to all displayed outputs: `MEASURED_TELEMETRY`, `REGULATORY_STATUTE`, `METOCEAN_API`, `MARKET_BENCHMARK`, `SIMULATED_SCENARIO`.

### Deliverable 5: Demonstration
* **Description:** Complete technical and real or simulated large-scale scenario with implementation guide and experimental results.
* **Key Components / Metrics:** Algorithm details, implementation guide, experimental results.
* **Acceptance Criteria:**
  1. Scenario 1 (Real Telemetry Replay): North Sea voyage (*Poseidon*, Southampton to Norwegian Fjords) benchmarked against recorded FuelCast telemetry.
  2. Scenario 2 (Multi-Port Scaled Cargo Fleet): Northern European Decarbonization Network (Rotterdam, Hamburg, Gothenburg, Oslo) transporting 50,000 TEU across 8 vessels evaluating VLSFO vs. Bio-Methanol vs. Green Ammonia and Shore Power.
  3. Step-by-step reproducible execution guide and test suite verifying all code locally.

---

## 3. Scope Boundaries & Constraints

1. **Academic/Research Demonstration:** Built for Smart India Hackathon jury evaluation; does not claim commercial enterprise classification society certification.
2. **Classical Simulation of Quantum Principles:** Executed entirely on classical CPU/GPU architectures. Real cloud QPUs are out-of-scope to avoid indeterminate external queue delays during live demonstrations.
3. **Licensing Protection:** In compliance with FuelCast's **CC BY-NC-ND 4.0** license, raw or modified Parquet files are never redistributed. The platform downloads/streams data via deterministic runtime scripts and uses synthetic fixtures for CI/CD.
4. **Generalization Honesty:** The platform explicitly notes that empirical FuelCast data covers cruise and offshore support vessels. Commercial cargo fleet modeling is handled via calibrated naval architecture physics (Admiralty / Holtrop-Mennen) scaled against EU MRV class averages.
