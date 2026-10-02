# Canonical Decision Log
**Project ID:** SIH26138  
**Document:** Canonical Decision Register & Evidence-Based Rationale  
**Authority:** Lead Engineering Orchestrator  
**Status:** Approved & Canonical  
**Version:** 1.0.0  
**Last Updated:** 2026-10-03  

---

## 1. Decision Log Summary

| Decision ID | Topic | Status | Date | Lead Determination | Evidence / Statutory Reference |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **D-01** | Classical Simulation vs. Real Quantum QPUs | Approved | 2026-10-03 | Classical simulation of Quantum-behaved PSO (MO-QPSO) and Q-KRR. | No physical QPU cloud queue delays during live hackathon demos; SIH specification requires "quantum-inspired" algorithms. |
| **D-02** | FuelCast 3-Vessel Generalization Strategy | Approved | 2026-10-03 | Two-tier architecture: empirical ML on 3 vessels; physics-informed hydrodynamic scaling for cargo fleet. | Training pure ML on 3 vessels fails on container/bulk ships; Holtrop-Mennen/Admiralty coefficient provides physical validity. |
| **D-03** | CC BY-NC-ND 4.0 Compliance & Data Handling | Approved | 2026-10-03 | Local runtime streaming/caching; zero redistribution of derivative Parquet tables; synthetic fixtures for CI/CD. | Hugging Face `krohnedigital/FuelCast` license terms explicitly forbid public distribution of derived/modified datasets. |
| **D-04** | Feature Leakage Prevention Protocol | Approved | 2026-10-03 | Strict exclusion of `sea_hours`, `sailing_distance`, `total_co2`, and cumulative flow meters. | Features allowing arithmetic reconstruction of target ($\text{fuel} \approx \text{rate} \times \text{hours}$) corrupt model validity. |
| **D-05** | IMO LCA Regulation Baseline | Approved | 2026-10-03 | Base lifecycle GHG factors on **MEPC.391(81)** (2024 LCA Guidelines) and FuelEU Maritime (EU) 2023/1805. | Resolution MEPC.376(80) was officially revoked and superseded by MEPC.391(81) in 2024. |
| **D-06** | Solver Evaluation Parity Standard | Approved | 2026-10-03 | Exactly 4,000 function evaluations across 10 random seeds for all solvers (MO-QPSO, NSGA-II, PSO). | Impartial benchmarking mandate in SIH Deliverable 5 requires identical computational budgets. |
| **D-08** | Infeasibility Handling Architecture | Approved | 2026-10-03 | Pre-solve slack variable diagnostics emitting actionable user guidance rather than solver crashes. | Prevents silent failures and negative numbers when users submit impossible cargo demands or tight deadlines. |
| **D-09** | FuelCast Target Ground-Truth & Sampling | Approved | 2026-10-03 | Target is instantaneous fuel mass flow rate `Consumer_Total_MomentaryFuel` in `kg/s` at 5-minute sampling intervals. | Hugging Face raw dataset metadata & schema: 3 parquets totaling 17.5 MB with 5-minute timestep index, not pre-aggregated daily summaries. |

---

## 2. Detailed Evidence & Trade-Off Analysis

### Decision D-01: Classical Simulation vs. Real Quantum Hardware
* **Issue:** Should the platform attempt to connect to cloud quantum hardware (e.g. IBM Quantum Experience via Qiskit) or simulate quantum principles classically?
* **Evidence:**
  - Fleet deployment is an NP-hard mixed-integer non-linear problem with hundreds of continuous speed and discrete allocation variables. Real NISQ devices have insufficient coherent qubits, high noise rates, and queuing latencies ranging from 10 minutes to several hours.
  - The official SIH26138 problem statement explicitly specifies: *"Quantum-inspired metaheuristic algorithms offer a promising approach by combining the global search capabilities of quantum principles with classical computing, enabling more effective solutions..."*
* **Alternative Considered:** Calling IBM Quantum APIs during the demonstration. Rejected due to high risk of network timeout, queue stalling, and inability to handle non-linear continuous constraints on current QPUs.
* **Lead Determination:** Implement genuine quantum-inspired mechanics (Schrödinger wavefunctions in delta-potential wells for QPSO, and Q-bit probability rotation gates for QIEA) running on classical CPUs/GPUs.

### Decision D-02: Reconciling the 3-Vessel FuelCast Limitation
* **Issue:** FuelCast contains sensor logs from only 3 ships (*Poseidon* [large cruise], *Triton* [small cruise], *Ceto* [OSV]). How can the platform claim to optimize commercial cargo fleets?
* **Evidence:**
  - A data-driven model trained on cruise vessels cannot learn the resistance characteristics of a 20,000 TEU container ship or Capesize bulker. Attempting to do so would be unscientific and easily exposed by naval architecture judges.
* **Alternative Considered:** Generating synthetic tabular noise and claiming it came from real container ships. Rejected as fraudulent.
* **Lead Determination:** Adopt an honest two-tier structure:
  1. *Empirical ML Tier:* Dedicated to the 3 FuelCast vessels where high-frequency telemetry exists, evaluating Q-KRR against LightGBM and Random Forest.
  2. *Physics-Informed Fleet Tier:* For cargo vessels, deploy hydrodynamic naval resistance equations ($P \propto \Delta^{2/3} V^3 + \Delta R_{wave}$) calibrated against official EU MRV vessel class averages.

### Decision D-03: Strict Compliance with FuelCast CC BY-NC-ND 4.0
* **Issue:** How can we ensure the project complies with the "NoDerivatives" and "NonCommercial" clauses of FuelCast?
* **Evidence:**
  - CC BY-NC-ND 4.0 explicitly states: *"If you remix, transform, or build upon the material, you may not distribute the modified material."*
* **Lead Determination:**
  - The repository shall contain zero modified Parquet/CSV data slices.
  - An automated pipeline script (`ingest_fuelcast.py`) will stream or download the raw files directly from Hugging Face into a git-ignored local cache at runtime.
  - Automated CI/CD unit tests will run against purely synthetic mock fixtures (`fixtures/synthetic_voyage.parquet`).

### Decision D-09: FuelCast Target Ground-Truth & Sampling Resolution
* **Issue:** Early Phase 0 working notes assumed FuelCast provided pre-aggregated daily fuel consumption in tonnes/day based on literature summaries.
* **Evidence:**
  - Inspection of the official Hugging Face repository metadata (`krohnedigital/FuelCast`) and dataset card `README.md` (Springer LNCS 2026 paper) revealed:
    - Files: `CPS_Poseidon.parquet`, `CPS_Triton.parquet`, `OSS_Ceto.parquet` (~17.5 MB total).
    - Sampling Rate: High-frequency 5-minute auto-logger records from KROHNE EcoMATE™ system.
    - True Target Variable: `Consumer_Total_MomentaryFuel` in **`kg / s`** (kilograms per second).
* **Lead Determination:** Reconcile all data dictionaries, API schemas, and mathematical integration equations to use instantaneous $\text{kg/s}$ fuel flow as the primary prediction target, integrated over voyage duration segments:
  $$\text{TotalFuel} = \sum_{k} \dot{m}_{f, k} \cdot \Delta t_k \times 10^{-3} \quad [\text{metric tonnes}]$$
  This establishes 100% empirical consistency with raw FuelCast sensor telemetry.

---

## 3. Unresolved Disagreements & Open Decisions

### Open Decision 1: Python Runtime Provisioning Method [RESOLVED]
* **Resolution:** Approved and verified. Python 3.11.9 was installed in user-scope without elevation (`TargetDir=C:\Users\Admin\AppData\Local\Programs\Python\Python311`), and project-local `.venv` was created and verified at `.venv/Scripts/python.exe`.

