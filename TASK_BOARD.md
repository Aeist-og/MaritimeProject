# Canonical Task Board
**Project ID:** SIH26138  
**Document:** Synchronized Task Board & Execution Register  
**Authority:** Lead Engineering Orchestrator  
**Status:** Approved & Canonical  
**Version:** 1.0.0  
**Last Updated:** 2026-10-03  

---

## 1. Governance Rules for Task Progression

Per mandatory governance rules:
- **Lead / Orchestrator:** Canonical requirements, architecture, task assignments, interface contracts, priorities, integration decisions, release readiness.
- **Specialist A (Data & Licensing Engineer):** Ingestion pipelines, FuelCast synthetic fixtures, IMO MEPC.391(81) LCA service, Open-Meteo REST service & offline cache.
- **Specialist B (Machine Learning & Physics Engineer):** Hydrodynamic resistance baseline, classical regressors, quantum-inspired Q-KRR predictor, leakage audit, chronological & LOVO evaluation harness.
- **Specialist C (Independent Scientific & Optimization Reviewer):** Independent mathematical review of formulation, constraints, data assumptions, delta-potential QPSO equations, and impartial benchmarking auditor.
- **Specialist D (Product Architecture & Full-Stack UI Engineer):** API schemas, FastAPI router integration, SSE streamer, modern React/Vite web UI, glassmorphic design system, 3D Pareto explorer, reporting.

Execution Rules:
- Every task has a single accountable owner. Single-file ownership is strictly enforced.
- Status values strictly reflect reality: `planned`, `in progress`, `implemented`, `tested`, `verified`, `blocked`.
- **No False Completion:** A task cannot be marked `tested` without test execution logs; it cannot be marked `verified` without lead inspection and cross-module integration.
- Tasks with file or logical dependencies cannot begin until their prerequisites are verified.

---

## 2. Phase 0: Audit & Architecture Baseline [VERIFIED]

| Task ID | Task Description | Owner | Status | Target Files | Prerequisites | Acceptance Test / Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T0.1** | Official SIH26138 PDF Requirements Extraction | Lead | `verified` | `SIH26138.pdf`, `PROJECT_CHARTER.md` | None | Visual PDF rendering verified; all 5 deliverables mapped. |
| **T0.2** | Data & Licensing Audit (FuelCast, IMO, EMSA) | Specialist A | `verified` | `reports/AGENT_A_DATA_AND_LICENSING.md`, `DATA_SOURCES.md`, `LICENSE_AND_LIMITATIONS.md` | None | CC BY-NC-ND 4.0 license confirmed; IMO MEPC.391(81) WtW factors baselined. |
| **T0.3** | Predictive Pipeline & Evaluation Design | Specialist B | `verified` | `reports/AGENT_B_PREDICTION_AND_EVALUATION.md`, `DATA_DICTIONARY.md` | T0.2 | 3-vessel generalization limits documented; physical unit formulas derived. |
| **T0.4** | Mathematical Formulation & Algorithm Research | Specialist C | `verified` | `reports/AGENT_C_OPERATIONS_RESEARCH_AND_ALGORITHMS.md`, `MATHEMATICAL_FORMULATION.md` | None | MINLP-MOOP formulated; QPSO delta-potential math & QIEA gates derived. |
| **T0.5** | Product Architecture & Verification Strategy | Specialist D | `verified` | `reports/AGENT_D_PRODUCT_ARCHITECTURE_AND_VERIFICATION.md`, `ARCHITECTURE.md`, `API_CONTRACTS.md` | None | FastAPI + Vite/React architecture approved; REST/SSE schemas defined. |
| **T0.6** | Multi-Agent Reconciliation & Canonical Baselining | Lead | `verified` | All 6 Canonical Governance Files | T0.1–T0.5 | Git commit `5d0717e` created; canonical governance instituted. |

---

## 3. Phase 1: Environment Setup, Runtimes, and Data Ingestion [IN PROGRESS]

| Task ID | Task Description | Owner | Status | Target Files | Prerequisites | Acceptance Tests |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T1.1** | Python 3.11 Runtime Provisioning & Virtualenv Setup | Lead | `verified` | `backend/requirements.txt`, `.venv/` | User Approval Granted | Verified: Python 3.11.9, pip 24.0, isolated `.venv` created. |
| **T1.2** | Core Backend Dependencies Installation | Lead | `planned` | `backend/requirements.txt` | T1.1 | `pytest`, `fastapi`, `numpy`, `scipy`, `pandas`, `pyarrow`, `scikit-learn` import cleanly. |
| **T1.3** | FuelCast Deterministic Ingestion & Synthetic Fixture Service | Specialist A | `planned` | `backend/app/services/fuelcast_service.py`, `backend/tests/fixtures/synthetic_voyage.parquet` | T1.2 | `test_fuelcast_ingestion.py` passes; verifies zero leakage columns; CC BY-NC-ND compliance check. |
| **T1.4** | IMO MEPC.391(81) Well-to-Wake LCA Service | Specialist A | `planned` | `backend/app/services/lca_service.py`, `backend/tests/test_emissions_lca.py` | T1.2 | `test_emissions_lca.py` passes; verifies exact WtW factors for VLSFO, MGO, LNG slip, Methanol, Ammonia. |
| **T1.5** | Open-Meteo REST Client & Offline Marine Cache | Specialist A | `planned` | `backend/app/services/weather_service.py`, `backend/tests/test_weather_service.py` | T1.2 | `test_weather_service.py` passes; verifies live API query and offline fallback on simulated network drop. |
| **T1.6** | Frontend Vite + React Initialization & Design Tokens | Specialist D | `planned` | `frontend/package.json`, `frontend/vite.config.js`, `frontend/src/styles/` | None (Runs parallel to T1.1) | `npm run build` succeeds; verifies Vanilla CSS tokens, dark mode palette, and zero Tailwind dependency. |
| **T1.7** | Feature Engineering & Leakage Protocol Verification | Specialist B | `planned` | `backend/app/models/feature_contract.py` | T1.2 | `test_leakage_contract.py` passes; automated assertion rejecting `sea_hours`, `distance`, `total_co2`. |
| **T1.8** | Independent Scientific Formulation & Benchmark Protocol Audit | Specialist C | `planned` | `reports/SPECIALIST_C_INDEPENDENT_AUDIT.md` | T1.2 | Formal sign-off on MINLP-MOOP constraints, delta-potential QPSO equations, and 4,000-eval budget parity. |

---

## 4. Phase 2: Hydrodynamic Physics & Quantum-Inspired Predictor [PLANNED]

| Task ID | Task Description | Owner | Status | Target Files | Prerequisites | Acceptance Tests |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T2.1** | Hydrodynamic Resistance & Admiralty Baseline | Specialist B | `planned` | `backend/app/models/physics_baseline.py` | T1.2 | `test_physics_units.py`: verifies $P \propto V^3$, positive wave added resistance ($\Delta R \ge 0$). |
| **T2.2** | Classical Baseline Regressors (Polynomial, RF, LightGBM) | Specialist B | `planned` | `backend/app/models/classical_baselines.py` | T1.3, T2.1 | `test_classical_models.py`: models train without leakage; cross-validation metrics logged. |
| **T2.3** | Quantum Kernel Ridge Regression (Q-KRR) & ZZ-Feature Map | Specialist B | `planned` | `backend/app/models/quantum_predictor.py` | T1.3, T2.1 | `test_quantum_predictor.py`: verifies unitary kernel matrix symmetry, positive semi-definiteness, inference latency $< 50\text{ms}$. |
| **T2.4** | Chronological & Leave-One-Vessel-Out (LOVO) Benchmark Harness | Specialist B | `planned` | `backend/tests/test_prediction_benchmark.py` | T2.1, T2.2, T2.3 | Evaluates RMSE, MAE, MAPE, $R^2$ on 70/15/15 time split and LOVO-CV across *Poseidon*, *Triton*, *Ceto*. |

---

## 5. Phase 3: Operations Research & Quantum-Inspired Optimization Engine [PLANNED]

| Task ID | Task Description | Owner | Status | Target Files | Prerequisites | Acceptance Tests |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T3.1** | MINLP-MOOP Objective Functions & Constraints Module | Specialist C | `planned` | `backend/app/optimization/objectives.py`, `backend/app/optimization/constraints.py` | T1.4, T2.1 | `test_objectives.py`: verifies $f_1, f_2, f_3$ calculations against manual test vectors. |
| **T3.2** | Multi-Objective Quantum-behaved PSO (MO-QPSO) Engine | Specialist C | `planned` | `backend/app/optimization/qpso_engine.py` | T3.1 | `test_qpso.py`: verifies delta-potential updates, $\beta(t)$ schedule, and Pareto archive maintenance. |
| **T3.3** | Quantum-Inspired Evolutionary Algorithm (QIEA) Engine | Specialist C | `planned` | `backend/app/optimization/qiea_engine.py` | T3.1 | `test_qiea.py`: verifies Q-bit probability updates and rotation gate operators for discrete vessel allocation. |
| **T3.4** | Classical Benchmark Solver (NSGA-II) Engine | Specialist C | `planned` | `backend/app/optimization/nsga2_engine.py` | T3.1 | `test_nsga2.py`: non-dominated sorting and crowding distance verification. |
| **T3.5** | Infeasibility Diagnostics & Slack Evaluator | Specialist C | `planned` | `backend/app/optimization/diagnostics.py` | T3.1 | `test_infeasibility.py`: verifies structured diagnostic output on capacity deficits and impossible transit deadlines. |
| **T3.6** | Impartial Solver Benchmark Suite (4,000 Evaluations Budget) | Specialist C | `planned` | `backend/tests/test_optimization_benchmark.py` | T3.2, T3.4 | Controlled 10-run comparison of MO-QPSO vs. NSGA-II; logs Hypervolume, IGD, Spacing, and runtime. |

---

## 6. Phase 4: API Layer, Streaming & End-to-End Verification [PLANNED]

| Task ID | Task Description | Owner | Status | Target Files | Prerequisites | Acceptance Tests |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T4.1** | Pydantic v2 Contracts & Provenance Schema | Specialist D | `planned` | `backend/app/schemas/` | T1.2 | `test_schemas.py`: validates all input/output payloads against `API_CONTRACTS.md`. |
| **T4.2** | FastAPI REST Endpoints Implementation | Specialist D | `planned` | `backend/app/api/` | T2.4, T3.6, T4.1 | `test_api_endpoints.py`: verifies HTTP 200/422 responses on predict, optimize, benchmark, and weather. |
| **T4.3** | Server-Sent Events (SSE) Live Progress Streamer | Specialist D | `planned` | `backend/app/api/routes_optimization.py` | T3.2, T4.2 | `test_sse_stream.py`: verifies streaming particle iterations and Pareto frontier updates. |
| **T4.4** | Complete Backend Test Suite Execution | Lead | `planned` | `backend/tests/` | T4.2, T4.3 | All unit, integration, and regression tests pass with zero failures. |

---

## 7. Phase 5: Modern Web Frontend & Interactive Decision Support UI [PLANNED]

| Task ID | Task Description | Owner | Status | Target Files | Prerequisites | Acceptance Tests |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **T5.1** | Fleet Manager & Interactive Vessel Cards | Specialist D | `planned` | `frontend/src/components/FleetCard.jsx` | T1.6, T4.2 | Renders specs, DWT capacity, speed bounds, fuel tags, and shore-power toggles. |
| **T5.2** | Scenario Builder & Route Weather Map | Specialist D | `planned` | `frontend/src/components/ScenarioBuilder.jsx`, `frontend/src/components/RouteMap.jsx` | T1.6, T4.2 | SVG route map displays waypoints, distances, and live metocean vectors. |
| **T5.3** | Interactive 3D/2D Pareto Frontier Explorer | Specialist D | `planned` | `frontend/src/components/ParetoPlot.jsx` | T1.6, T4.3 | Interactive scatter plot; selecting Pareto point updates vessel dispatch tables dynamically. |
| **T5.4** | Infeasibility Alert Modal & Guidance | Specialist D | `planned` | `frontend/src/components/InfeasibilityModal.jsx` | T1.6, T4.2 | Red/amber alert modal renders numerical deficits with remediation suggestions. |
| **T5.5** | Solver Benchmark Table & Convergence Graphs | Specialist D | `planned` | `frontend/src/components/BenchmarkTable.jsx` | T1.6, T4.2 | Renders comparative Hypervolume, IGD, and convergence curves between QPSO and NSGA-II. |
| **T5.6** | Audit-Grade Report Generator (PDF/JSON Export) | Specialist D | `planned` | `frontend/src/components/ReportGenerator.jsx` | T1.6, T4.2 | One-click export of complete audit dossier with provenance tags and equations. |
| **T5.7** | End-to-End System Demonstration Verification | Lead | `planned` | Entire Integrated Platform | T4.4, T5.1–T5.6 | Lead tests complete user workflows across both scenarios; verifies release readiness. |
