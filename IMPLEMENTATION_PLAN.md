# Implementation Plan and Build Sequence
**Project:** SIH26138 — Green Fleet Optimization Platform  
**Document:** Phased Engineering Roadmap and Dependency Graph  
**Status:** Approved & Baselined  

---

## 1. Phased Engineering Roadmap

```mermaid
gantt
    title SIH26138 Phased Engineering Implementation Roadmap
    dateFormat  YYYY-MM-DD
    section Phase 0: Audit & Architecture
    Feasibility, Data & License Audit   :done, p0_1, 2026-10-01, 2026-10-03
    section Phase 1: Environment & Data
    Python & Dependencies Setup         :active, p1_1, 2026-10-03, 2026-10-04
    FuelCast & Open-Meteo Ingestion     :p1_2, 2026-10-03, 2026-10-04
    section Phase 2: Predictor & Physics
    Hydrodynamic Resistance Baseline   :p2_1, 2026-10-04, 2026-10-05
    Quantum-Inspired Q-KRR Predictor    :p2_2, 2026-10-04, 2026-10-06
    Chronological & LOVO-CV Benchmark  :p2_3, 2026-10-05, 2026-10-06
    section Phase 3: Optimization Core
    MO-QPSO & QIEA Engine               :p3_1, 2026-10-05, 2026-10-07
    NSGA-II Classical Benchmark Solver  :p3_2, 2026-10-06, 2026-10-07
    Infeasibility Diagnostic Engine     :p3_3, 2026-10-06, 2026-10-07
    section Phase 4: API & Verification
    FastAPI Endpoints & Pydantic Schemas:p4_1, 2026-10-07, 2026-10-08
    Automated Test Suite (pytest)       :p4_2, 2026-10-07, 2026-10-08
    section Phase 5: Modern Web UI
    Vite + React Core Design System     :p5_1, 2026-10-08, 2026-10-09
    3D Pareto Explorer & Route Maps     :p5_2, 2026-10-08, 2026-10-10
    End-to-End System Demo Verification :p5_3, 2026-10-09, 2026-10-10
```

---

## 2. Phase Breakdown and Work Packages

### Phase 1: Runtime Setup, Data Ingestion, and Baseline Schemas
* **Task 1.1:** Provision Python runtime (Python 3.11+ via `winget` or isolated standalone directory), create virtual environment (`venv`), and install dependencies (`fastapi`, `uvicorn`, `numpy`, `scipy`, `pandas`, `pyarrow`, `scikit-learn`, `pydantic`).
* **Task 1.2:** Implement `scripts/ingest_fuelcast.py` to stream/download raw FuelCast parquets from Hugging Face into git-ignored cache and generate deterministic preprocessed splits.
* **Task 1.3:** Build `services/weather_service.py` to query Open-Meteo Marine REST API with fallback to cached North Sea and Mediterranean wave/wind profiles.
* **Task 1.4:** Build `services/lca_service.py` encoding the complete IMO MEPC.391(81) Well-to-Wake emission factor matrix.

### Phase 2: Hydrodynamic Physics and Quantum-Inspired Prediction
* **Task 2.1:** Implement `models/physics_baseline.py`: Admiralty cubic resistance law + Kwon wave added resistance formula + shallow water corrections.
* **Task 2.2:** Implement `models/quantum_predictor.py`: Quantum Kernel Ridge Regression (Q-KRR) with parameterized ZZ-entangling feature maps and Chebyshev polynomial quantum maps.
* **Task 2.3:** Implement `models/classical_baselines.py`: Polynomial Ridge Regression, Random Forest, and LightGBM regressors.
* **Task 2.4:** Build automated evaluation harness: 70/15/15 chronological forward split and Leave-One-Vessel-Out (LOVO) cross-validation across *Poseidon*, *Triton*, and *Ceto*. Compute RMSE, MAE, MAPE, $R^2$, and latency.

### Phase 3: Operations Research & Quantum-Inspired Optimization Engine
* **Task 3.1:** Implement MINLP-MOOP objective functions: Fuel mass ($f_1$), Operational Cost ($f_2$), and WtW GHG ($f_3$).
* **Task 3.2:** Implement `optimization/qpso_engine.py`: Delta-potential Quantum-behaved PSO (MO-QPSO) with dynamic contraction-expansion parameter $\beta(t)$ and Pareto archive.
* **Task 3.3:** Implement `optimization/qiea_engine.py`: Q-bit probability representation with quantum rotation gates for discrete vessel-to-route assignment.
* **Task 3.4:** Implement `optimization/nsga2_engine.py`: Classical Multi-Objective Genetic Algorithm with non-dominated sorting and crowding distance.
* **Task 3.5:** Implement `optimization/diagnostics.py`: Formal constraint slack evaluation detecting capacity deficits and deadline violations.
* **Task 3.6:** Build solver benchmark runner: Executing 10 seeded replications of MO-QPSO vs. NSGA-II vs. Standard PSO under identical 4,000-evaluation budgets, outputting Hypervolume and Spacing metrics.

### Phase 4: API Integration, Serialization, and Automated Testing
* **Task 4.1:** Build FastAPI endpoints (`/api/v1/predict/fuel`, `/api/v1/optimize/fleet`, `/api/v1/benchmark/solvers`, `/api/v1/metocean/forecast`, `/api/v1/reports/export`).
* **Task 4.2:** Implement SSE streaming endpoint (`/api/v1/optimize/stream`) emitting real-time particle swarm iteration progress and Pareto frontier snapshots.
* **Task 4.3:** Build automated verification test suite:
  - `tests/test_physics_units.py`: Verifies kg/s to t/day conversion, positive resistance monotonicity.
  - `tests/test_emissions_lca.py`: Validates IMO MEPC.391(81) WtW factors for bio-methanol, green ammonia, and shore power.
  - `tests/test_infeasibility.py`: Verifies structured error responses on impossible demands.
  - `tests/test_solvers.py`: Verifies deterministic repeatability on fixed random seeds.

### Phase 5: Modern Web Frontend and Interactive Decision Support UI
* **Task 5.1:** Initialize Vite + React frontend with a Vanilla CSS design system (deep navy maritime palette, translucent glassmorphism cards, glowing accents, responsive flex/grid layouts).
* **Task 5.2:** Build Fleet & Scenario Manager: interactive vessel cards showing DWT, design speeds, fuel compatibility, and shore power switches.
* **Task 5.3:** Build Route & Weather Map: SVG/Canvas ocean route viewer with waypoint coordinates, distance, and live metocean wave/wind vector overlays.
* **Task 5.4:** Build 3D/2D Interactive Pareto Frontier Explorer: scatter plot with hover tooltips displaying trade-offs; clicking a solution dynamically populates the vessel dispatch table.
* **Task 5.5:** Build Infeasibility Alert Modal: presenting clear visual diagnosis of capacity or schedule violations with actionable suggestions.
* **Task 5.6:** Build Audit-Grade Report Generator: one-click export of timestamped reports containing input parameters, equations, convergence curves, and comparative emission reductions.

---

## 3. Parallelization Matrix & Task Dependencies

| Work Package | Safe to Run in Parallel With | Strict Prerequisite Tasks | Blocks |
| :--- | :--- | :--- | :--- |
| **WP 1.1 (Python Runtime)** | WP 5.1 (Vite Frontend Init) | None (Phase 0 Approval) | WP 1.2, WP 2.1, WP 3.1 |
| **WP 1.2 (FuelCast Ingestion)** | WP 1.3 (Weather), WP 1.4 (LCA) | WP 1.1 | WP 2.2, WP 2.4 |
| **WP 1.3 (Metocean Service)** | WP 1.2 (FuelCast), WP 1.4 (LCA) | WP 1.1 | WP 2.1, WP 4.1 |
| **WP 1.4 (LCA Emission Base)** | WP 1.2, WP 1.3 | None | WP 3.1, WP 4.1 |
| **WP 2.1 (Hydrodynamic Baseline)**| WP 3.2 (QPSO Math), WP 5.1 (UI) | WP 1.1 | WP 2.4, WP 3.1 |
| **WP 2.2 (Quantum Predictor)** | WP 2.3 (Classical Baselines) | WP 1.2, WP 2.1 | WP 2.4, WP 4.1 |
| **WP 3.2 (MO-QPSO Solver)** | WP 3.4 (NSGA-II Solver) | WP 1.1 | WP 3.6, WP 4.1 |
| **WP 3.4 (NSGA-II Baseline)** | WP 3.2 (MO-QPSO Solver) | WP 1.1 | WP 3.6, WP 4.1 |
| **WP 3.5 (Infeasibility Engine)**| WP 3.2, WP 3.4 | WP 3.1 | WP 4.1, WP 5.5 |
| **WP 4.1 (FastAPI Endpoints)** | WP 5.2 (UI Components) | WP 2.2, WP 3.2, WP 3.5 | WP 4.2, WP 5.4 |
| **WP 5.1 (Frontend Setup)** | WP 1.1, WP 2.1, WP 3.1 | None | WP 5.2, WP 5.3, WP 5.4 |
| **WP 5.4 (Pareto Explorer)** | WP 5.5 (Infeasibility Modal) | WP 4.1, WP 5.1 | WP 5.6 |
