# Architecture Specification & Module Boundaries
**Project ID:** SIH26138  
**Document:** Canonical System Architecture Baseline  
**Authority:** Lead Engineering Orchestrator  
**Status:** Approved & Canonical  
**Version:** 1.0.0  
**Last Updated:** 2026-10-03  

---

## 1. Architectural Principles

1. **Strict Separation of Scientific Core and User Interface:** The backend owns all physical laws, machine learning, optimization heuristics, regulatory emission factors, and data validation. The frontend is a pure client rendering state, interactive plots, and user workflows.
2. **Deterministic Physics Anchoring:** Pure machine learning is never used unconstrained; all speed-consumption relationships are anchored by hydrodynamic naval architecture baselines (Admiralty coefficient and wave added resistance) to guarantee physical plausibility.
3. **Data Provenance & Traceability:** Every API response carries metadata indicating the provenance of values (`MEASURED_TELEMETRY`, `REGULATORY_STATUTE`, `METOCEAN_API`, `MARKET_BENCHMARK`, `SIMULATED_SCENARIO`).
4. **Resilient Offline Operation:** In the event of external API latency or network failure during live hackathon demos, the platform transparently falls back to cached local metocean and voyage profiles.

---

## 2. High-Level Architectural Diagram

```mermaid
flowchart TB
    subgraph Client ["Frontend Client (React 18 + Vite)"]
        UI_Nav[Navigation & Workspace Header]
        UI_Fleet[Fleet Manager & Vessel Profiles]
        UI_Builder[Voyage & Cargo Scenario Builder]
        UI_Sim[Optimization Cockpit & Live SSE Monitor]
        UI_Pareto[Interactive 3D/2D Pareto Explorer]
        UI_Route[Route & Metocean Weather Viewer]
        UI_Infeas[Infeasibility Alert & Diagnostic Modal]
        UI_Report[PDF & JSON Audit Report Generator]
    end

    subgraph Gateway ["API & Communication Layer (FastAPI)"]
        API_Router[REST API Router /api/v1]
        SSE_Stream[SSE Optimization Progress Streamer]
        Pydantic_Val[Pydantic v2 Contract Validator]
    end

    subgraph Core ["Scientific Core Engine"]
        Phys_Engine[Physics Baseline: Admiralty & Holtrop-Mennen]
        Q_Predictor[Quantum-Inspired Predictor: Q-KRR / ZZ-Feature Map]
        MO_QPSO[Multi-Objective QPSO Solver Engine]
        NSGA_II[NSGA-II Baseline Solver Engine]
        LCA_Calc[IMO MEPC.391(81) Well-to-Wake Carbon Engine]
        Infeas_Diag[Constraint Violation & Infeasibility Diagnoser]
    end

    subgraph Persistence ["Data & Cache Storage"]
        Cache_FuelCast[(FuelCast Raw & Cleaned Parquet Cache)]
        DB_Vessels[(EU MRV Vessel Baseline Repository)]
        DB_LCA[(IMO/FuelEU Regulatory Emission Factors)]
        OpenMeteo_Client[Open-Meteo REST Weather Client]
    end

    Client <==>|JSON REST / Server-Sent Events| Gateway
    Gateway --> Pydantic_Val
    Pydantic_Val --> Core
    Core --> Persistence
```

---

## 3. Module Boundaries & Responsibilities

### 3.1 Backend Modules (`backend/app/`)
* **`core/`**: Configuration, logging, exception handlers, and security headers.
* **`schemas/`**: Pydantic v2 contracts defining every request/response object, type validations, and provenance schemas.
* **`services/`**:
  - `fuelcast_service.py`: Automated ingestion, caching, and preprocessing of FuelCast Parquet files.
  - `lca_service.py`: Exact implementation of IMO MEPC.391(81) and FuelEU Maritime Well-to-Wake carbon intensity factors.
  - `weather_service.py`: REST client for Open-Meteo Marine API with offline local fallback profiles.
* **`models/`**:
  - `physics_baseline.py`: Admiralty cubic resistance equation, Kwon wave added resistance formula, Holtrop-Mennen skin friction, and shallow water correction.
  - `quantum_predictor.py`: Quantum Kernel Ridge Regression (Q-KRR) with parameterized ZZ-entangling feature maps and Chebyshev polynomial quantum maps simulated via classical linear algebra.
  - `classical_baselines.py`: Scikit-learn Polynomial Ridge, Random Forest, and LightGBM models.
* **`optimization/`**:
  - `objectives.py`: Vectorized calculators for Fuel Mass ($f_1$), OPEX ($f_2$), and WtW GHG ($f_3$).
  - `constraints.py`: Strict validation for cargo demand, transit deadlines, speed bounds, fuel compatibility, and shore power.
  - `qpso_engine.py`: Multi-Objective Quantum-behaved Particle Swarm Optimization (MO-QPSO) utilizing Delta-potential wavefunctions and dynamic CE scheduling $\beta(t)$.
  - `qiea_engine.py`: Quantum-Inspired Evolutionary Algorithm with Q-bit probability amplitudes and rotation gate updates for discrete vessel allocation.
  - `nsga2_engine.py`: Multi-Objective Genetic Algorithm (NSGA-II) for impartial baseline benchmarking.
  - `diagnostics.py`: Formal slack variable evaluation generating human-readable infeasibility diagnostics.
* **`api/`**: FastAPI routers mapping HTTP endpoints to service and engine calls.

### 3.2 Frontend Modules (`frontend/src/`)
* **`styles/`**: Vanilla CSS design system (tokens, deep maritime palette, glassmorphism utilities, micro-animations, modern typography). TailwindCSS is excluded in accordance with system guidelines.
* **`components/`**:
  - `FleetCard.jsx`: Interactive vessel specs, capacity gauges, fuel compatibility badges, and shore-power toggles.
  - `ScenarioBuilder.jsx`: Origin/destination selector, nautical distance, cargo demand input, and deadline slider.
  - `ParetoPlot.jsx`: Interactive 2D/3D scatter of non-dominated solutions; clicking any point dynamically populates the vessel dispatch table.
  - `RouteMap.jsx`: SVG ocean route map rendering waypoints and forecasted wave/wind vector overlays.
  - `InfeasibilityModal.jsx`: Visual diagnostic modal rendering numerical constraint deficits and actionable remediation advice.
  - `BenchmarkTable.jsx`: Head-to-head comparison table displaying Hypervolume, IGD, Spacing, and latency metrics across MO-QPSO, NSGA-II, and Standard PSO.
  - `ReportGenerator.jsx`: Client-side structured summary and PDF/JSON export trigger.

---

## 4. Communication & Runtime Contracts

1. **Protocol:** HTTP/1.1 REST for standard CRUD and execution requests; Server-Sent Events (`text/event-stream`) for streaming optimization iterations to the browser in real time.
2. **Data Serialization:** Strictly UTF-8 encoded JSON.
3. **Execution Isolation:** All heavy numerical calculations run asynchronously in FastAPI thread pools (`asyncio.to_thread`) to prevent blocking the event loop.
4. **Local Host Ports:**
   - Backend: `http://localhost:8000` (FastAPI + Uvicorn)
   - Frontend: `http://localhost:5173` (Vite Dev Server)
