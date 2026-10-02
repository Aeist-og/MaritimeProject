# Risks and Open Questions
**Project:** SIH26138 — Green Fleet Optimization Platform  
**Document:** Risk Assessment Matrix and Decisions Requiring Human Approval  
**Status:** Approved & Baselined  

---

## 1. Prioritized Risk Assessment Matrix

| Risk ID | Risk Description | Severity | Likelihood | Impact on Project | Concrete Mitigation Strategy |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **R-01** | **Dataset Licensing Violation (CC BY-NC-ND 4.0):** Committing modified FuelCast Parquet files or publishing derived commercial datasets violates upstream copyright. | **CRITICAL** | Low (with controls) | Disqualification from hackathon; legal takedown. | 1. Never commit raw or modified FuelCast Parquet files to Git.<br>2. Build a runtime streaming/caching ingestion script.<br>3. Use synthetic fixtures for CI/CD. |
| **R-02** | **Narrow Generalization of 3-Vessel Dataset:** FuelCast only contains 3 ships (*Poseidon*, *Triton*, *Ceto*). Pure ML will fail or make unphysical predictions on commercial cargo ships. | **HIGH** | High | Loss of credibility under technical jury questioning. | Deploy a two-tier hybrid architecture: empirical ML evaluated on FuelCast vessels; physics-informed Admiralty resistance scaling calibrated on EU MRV for cargo fleets. |
| **R-03** | **Unsubstantiated Quantum Supremacy Claims:** Claiming "quantum advantage" or superior convergence without experimental evidence will be immediately challenged by optimization judges. | **HIGH** | High | Technical reputational damage. | 1. Strictly frame as classical Quantum-Inspired metaheuristics (QPSO, QIEA, Q-KRR).<br>2. Run impartial benchmark suite against NSGA-II under identical evaluation budgets. |
| **R-04** | **Target Leakage in ML Models:** Using variables like sea hours, sailed distance, or cumulative meter values will yield artificially high $R^2 > 0.99$ that fails in real dispatch. | **HIGH** | Medium | Invalidated research results. | Enforce strict automated leakage tests rejecting any feature set containing time/distance or emission totals. |
| **R-05** | **Absence of Local Python Runtime:** The current Windows environment does not have Python installed in PATH (only Microsoft Store stubs). | **HIGH** | High | Inability to run backend Python scientific code. | Provision Python 3.11+ using `winget install Python.Python.3.11` or set up an isolated local Python environment. |
| **R-06** | **External API Outages During Live Demo:** Open-Meteo or Hugging Face could experience network latency or downtime during the jury demonstration. | **MEDIUM** | Medium | Demo failure or UI hanging. | Implement offline fallback cache for all external APIs: pre-cached North Sea voyage weather and local synthetic voyage data. |
| **R-07** | **Infeasible Scenario User Confusion:** Users entering impossible demands or tight deadlines seeing optimizer crash or produce negative numbers. | **MEDIUM** | Medium | Poor user experience. | Infeasibility Diagnostic Engine that catches violations prior to optimization and renders clear amber/red remediation cards. |

---

## 2. Blockers and Decisions Requiring Human / Stakeholder Approval

Before proceeding past the Phase 0 gate into Phase 1 implementation, the following decisions require formal human approval:

### Decision 1: Python Runtime Installation Method
- **Context:** The environment currently has Node.js v24 and Git, but `python.exe` is an unmapped Microsoft Store shortcut.
- **Options:**
  - **Option A (Recommended):** Install official Python 3.11 via `winget install Python.Python.3.11 --silent` via PowerShell.
  - **Option B:** Install a standalone portable embedded Python distribution into the project folder.
- **Approval Needed:** Permission to execute `winget install` for Python 3.11.

### Decision 2: Bounding of the Quantum-Inspired Optimization Engine
- **Context:** Does the jury expect a classical simulation of quantum-inspired metaheuristics (MO-QPSO and Q-KRR), or an actual Qiskit/Pennylane circuit simulation targeting quantum simulators (Aer)?
- **Recommendation:** Proceed with classical simulation of MO-QPSO and Q-KRR (fast, robust, runs in $< 2$ seconds locally). An optional Qiskit state-vector demonstration script can be provided as a supplementary research asset.

### Decision 3: Scenario Geographical Scope for the Demonstration
- **Context:** Which maritime operational corridors should be featured in the primary demonstration?
- **Recommendation:**
  1. **Scenario 1 (Real Hindcast):** North Sea Cruise Route (*Poseidon*, Southampton to Norwegian Fjords, utilizing real FuelCast telemetry and Open-Meteo hindcast weather).
  2. **Scenario 2 (Multi-Port Cargo Deployment):** Northern European Decarbonization Network (Rotterdam, Hamburg, Gothenburg, Oslo) transporting 50,000 TEU across 8 vessels evaluating VLSFO vs. Bio-Methanol vs. Green Ammonia and Shore Power.

---

## 3. Checks and Verifications Already Executed

In Phase 0, the orchestrator performed the following concrete verifications:
1. **Workspace & Runtime Audit:**
   - Operating System: Windows 11.
   - Node.js: `v24.19.0` (Verified).
   - NPM: `11.17.0` (Verified).
   - Git: `2.55.0.windows.5` (Verified).
   - Python: WindowsApp stub detected; needs `winget` installation (Logged as Decision 1).
   - Winget: `v1.29.380` (Available).
2. **Official Problem Statement Extraction:**
   - PDF `SIH26138.pdf` located, inspected, and transcribed from raw document visual rendering.
   - All 5 required deliverables and metrics mapped directly into the engineering specification.
3. **Dataset Provenance & Licensing Inspection:**
   - Hugging Face repository `krohnedigital/FuelCast` audited.
   - License confirmed as **CC BY-NC-ND 4.0**; compliance directives instituted.
4. **Regulatory Standards Grounding:**
   - Verified that IMO Resolution MEPC.376(80) has been superseded by **MEPC.391(81)** (2024 LCA Guidelines).
   - Baselined Well-to-Wake emission factors for VLSFO, MGO, LNG (with methane slip), Methanol, Ammonia, Hydrogen, and Shore Power.
5. **Git Repository Initialization:**
   - Clean Git repository initialized at `C:\Users\Admin\.gemini\antigravity-ide\scratch\sih26138_green_fleet`.
