# System Architecture and API Design
**Project:** SIH26138 — Green Fleet Optimization Platform  
**Document:** End-to-End System Architecture and Technical Interface Specification  
**Status:** Approved & Baselined  

---

## 1. Architectural Philosophy

The SIH26138 Green Fleet Platform couples a high-performance **Python Scientific Backend** with a modern **React Web Frontend**. 
- **Separation of Concerns:** The backend handles physical modeling, machine learning inference, metaheuristic search, and regulatory carbon accounting. The frontend focuses entirely on high-fidelity user workflows, scenario exploration, 3D Pareto frontier interaction, and audit-grade reporting.
- **Traceability by Design:** Every payload returned from the backend includes a `provenance` metadata block stating the origin of model weights, regulatory factors, and metocean sources.
- **Zero Fabrication:** The system displays strictly measured telemetry, documented regulatory constants, or explicitly calculated simulation results.

---

## 2. Component Architecture Diagram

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

    subgraph Engine ["Scientific Core Engine"]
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
    Pydantic_Val --> Engine
    Engine --> Persistence
```

---

## 3. Directory and Module Organization

```
sih26138_green_fleet/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                     # FastAPI entrypoint, CORS, routers
│   │   ├── api/
│   │   │   ├── __init__.py
│   │   │   ├── routes_prediction.py    # /api/v1/predict/fuel
│   │   │   ├── routes_optimization.py  # /api/v1/optimize/fleet
│   │   │   ├── routes_benchmark.py     # /api/v1/benchmark/solvers
│   │   │   ├── routes_metocean.py      # /api/v1/metocean/forecast
│   │   │   └── routes_reports.py       # /api/v1/reports/export
│   │   ├── core/
│   │   │   ├── config.py               # Application configuration
│   │   │   └── logging.py              # Structured logging
│   │   ├── models/
│   │   │   ├── physics_baseline.py     # Admiralty, Holtrop-Mennen, wave resistance
│   │   │   ├── quantum_predictor.py    # Q-KRR, ZZ-feature maps, Chebyshev maps
│   │   │   └── classical_baselines.py  # Polynomial Ridge, Random Forest, LightGBM
│   │   ├── optimization/
│   │   │   ├── qpso_engine.py          # Quantum-behaved PSO (MO-QPSO)
│   │   │   ├── qiea_engine.py          # Quantum-Inspired Evolutionary Algorithm
│   │   │   ├── nsga2_engine.py         # Classical NSGA-II baseline
│   │   │   ├── objectives.py           # Fuel, OPEX, WtW GHG calculators
│   │   │   ├── constraints.py          # Cargo, speed, deadline, fuel compatibility
│   │   │   └── diagnostics.py          # Infeasibility diagnostic parser
│   │   ├── schemas/
│   │   │   ├── pydantic_models.py      # Strict API input/output models
│   │   │   └── provenance.py           # Data provenance and audit tags
│   │   └── services/
│   │       ├── fuelcast_service.py     # FuelCast dataset loader & cache
│   │       ├── lca_service.py          # IMO MEPC.391(81) emission factors
│   │       └── weather_service.py      # Open-Meteo REST integration
│   ├── tests/
│   │   ├── test_physics_units.py       # Unit conversions and physical laws
│   │   ├── test_emissions_lca.py       # IMO WtW carbon factor compliance
│   │   ├── test_infeasibility.py       # Impossible scenario detection
│   │   └── test_solvers.py             # Determinism & evaluation budget parity
│   └── requirements.txt
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── components/
│   │   │   ├── FleetCard.jsx           # Vessel card with specs & fuels
│   │   │   ├── ScenarioBuilder.jsx     # Route, demand & deadline form
│   │   │   ├── ParetoPlot.jsx          # Interactive 2D/3D scatter of Pareto front
│   │   │   ├── RouteMap.jsx            # Waypoints with weather overlay
│   │   │   ├── InfeasibilityModal.jsx  # Red/amber diagnostic alert
│   │   │   └── BenchmarkTable.jsx      # QPSO vs NSGA-II metrics table
│   │   ├── styles/
│   │   │   ├── index.css               # Vanilla CSS design tokens & utilities
│   │   │   ├── glassmorphism.css       # Translucent cards, sleek borders
│   │   │   └── typography.css          # Modern font styling
│   │   ├── App.jsx                     # Root application view
│   │   └── main.jsx                    # Vite React entrypoint
│   ├── package.json
│   └── vite.config.js
└── docs/                               # Baselined engineering specifications
```

---

## 4. End-to-End REST API Specification

### 4.1 Prediction Endpoint: POST `/api/v1/predict/fuel`
* **Purpose:** Computes fuel consumption ($F_{day}$ in $\text{t/day}$ and $\dot{m}_f$ in $\text{kg/s}$) for a candidate vessel state.
* **Request Contract (JSON):**
  ```json
  {
    "vessel_id": "V-POS-01",
    "vessel_type": "CruiseLarge",
    "displacement_tonnes": 45000.0,
    "speed_knots": 18.5,
    "load_factor": 0.85,
    "weather": {
      "wave_height_m": 2.4,
      "wave_direction_deg": 135.0,
      "wave_period_s": 7.2,
      "wind_speed_knots": 22.0,
      "wind_direction_deg": 120.0
    },
    "predictor_mode": "HYBRID_QUANTUM"
  }
  ```
* **Response Contract (JSON):**
  ```json
  {
    "status": "SUCCESS",
    "fuel_flow_kg_s": 1.1574,
    "daily_fuel_consumption_t_day": 100.0,
    "physics_baseline_t_day": 94.2,
    "quantum_residual_delta_t_day": 5.8,
    "provenance": {
      "model_type": "Q-KRR (Chebyshev/ZZ-Map) + Admiralty Baseline",
      "dataset_anchor": "FuelCast Poseidon Telemetry",
      "units": "kg/s and t/day"
    }
  }
  ```

### 4.2 Fleet Optimization Endpoint: POST `/api/v1/optimize/fleet`
* **Purpose:** Solves the multi-objective fleet deployment problem using MO-QPSO or chosen solver.
* **Request Contract:** Accepts routes (origin, destination, distance, cargo demand, deadline), fleet candidate vessels (capacities, speeds, compatible fuels), economic parameters (fuel prices, shore electricity rate, carbon tax), and algorithm parameters ($N_{pop}, T_{max}, \text{seed}$).
* **Response Contract:** Returns `status` (`FEASIBLE` or `INFEASIBLE`), execution time, Pareto front list (fuel mass, total cost, lifecycle emissions, vessel assignments, speeds, fuels), or structured `infeasibility_diagnostics`.

### 4.3 Solver Benchmarking Endpoint: POST `/api/v1/benchmark/solvers`
* **Purpose:** Executes head-to-head comparison between **MO-QPSO**, **NSGA-II**, and **Standard PSO** under identical evaluation budgets.
* **Response Contract:** Returns mean and standard deviation of Hypervolume, Inverted Generational Distance, Spacing metric, and wall-clock convergence time across 10 replications.

---

## 5. UI/UX Design System Specification

- **Color Palette:**
  - Background: Deep Maritime Navy (`#0A1128`, `#001F3F`).
  - Surface Cards: Translucent Slate Glass (`rgba(16, 29, 66, 0.75)` with `backdrop-filter: blur(12px)`).
  - Primary Accent: Cyan Glow (`#00E5FF`).
  - Secondary Accent: Emerald Green (`#00E676`) for sustainable zero-emission metrics.
  - Warning/Infeasibility Accent: Bright Amber / Crimson (`#FFAB00` / `#FF1744`).
  - Text: Polar White (`#F0F6FC`) and Muted Steel (`#8B949E`).
- **Typography:** Modern sans-serif (`Inter`, system fallbacks) with tabular monospace figures (`JetBrains Mono`, `Consolas`) for numerical matrices, units, and coordinates.
