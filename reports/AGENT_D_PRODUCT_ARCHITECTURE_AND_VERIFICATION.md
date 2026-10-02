# Agent D: Product Architecture and Verification Research Report
**Project:** SIH26138 — Quantum-Inspired Fuel Consumption Prediction and Green Fleet Optimization  
**Role:** Product Architecture and Verification Researcher  
**Date:** 2026-10-03  
**Status:** Complete — Decision Ready

---

## 1. Executive Summary

This report establishes the end-to-end technical system architecture, API specifications, user workflows, automated testing methodology, and implementation sequence for the SIH26138 platform, directly addressing **Deliverables 4 & 5**:
- **Deliverable 4:** Software Platform / Decision Support System (UI, API, scenario simulation, fleet allocation visualization, emission profiles, report generation).
- **Deliverable 5:** Demonstration (real or simulated large-scale scenario, implementation guide, experimental results).

The platform couples a high-performance **Python Scientific Backend** (FastAPI, NumPy, Pandas, Scipy, Scikit-learn, QPSO/QIEA metaheuristic engine) with a **Modern Web Frontend** (React + Vite + Vanilla CSS design system featuring dark mode, glassmorphism, responsive data tables, interactive 3D Pareto frontier visualization, and voyage weather route overlays).

---

## 2. High-Level System Architecture

```mermaid
graph TD
    subgraph UI ["Modern Web Frontend (React + Vite)"]
        A1[Fleet & Vessel Manager] --> B1[Scenario & Route Builder]
        B1 --> C1[Optimization Control & Live Monitor]
        C1 --> D1[Interactive 3D Pareto Frontier Explorer]
        D1 --> E1[Vessel Route & Metocean Profile]
        D1 --> F1[Infeasibility & Compliance Auditor]
        D1 --> G1[Audit-Grade Report Generator]
    end

    subgraph API ["REST API Layer (FastAPI / Pydantic)"]
        H1[/api/v1/health]
        H2[/api/v1/predict/fuel]
        H3[/api/v1/optimize/fleet]
        H4[/api/v1/benchmark/solvers]
        H5[/api/v1/metocean/forecast]
        H6[/api/v1/reports/export]
    end

    subgraph Core ["Scientific Computing & Engine Core"]
        I1[Physics-Informed Baseline Module<br/>Admiralty + Holtrop-Mennen]
        I2[Quantum-Inspired Predictor<br/>Q-KRR / ZZ-Feature Map]
        I3[Multi-Objective Engine<br/>MO-QPSO & QIEA Solvers]
        I4[Classical Solvers<br/>NSGA-II & Linearized MILP]
        I5[Regulatory Emission Engine<br/>IMO MEPC.391(81) WtW]
        I6[Infeasibility Diagnostic Engine]
    end

    subgraph Data ["Data & Storage Layer"]
        J1[(FuelCast Cleaned Parquet / Fixtures)]
        J2[(EU MRV Vessel Calibration Base)]
        J3[(IMO & FuelEU Regulatory Factor DB)]
        J4[(Open-Meteo REST Weather Service)]
    end

    UI <-->|JSON REST / SSE Stream| API
    API --> Core
    Core --> Data
```

---

## 3. Strict REST API Contracts

All schemas are strictly typed using Pydantic v2. Field units and validation bounds are enforced explicitly.

### 3.1 POST `/api/v1/predict/fuel`
Calculates predicted fuel consumption and mass flow rate for a specific vessel under given operating and environmental conditions.

**Request Schema:**
```json
{
  "vessel_id": "V-POS-01",
  "vessel_type": "CruiseLarge",
  "displacement_tonnes": 45000.0,
  "speed_knots": 18.5,
  "load_factor": 0.85,
  "weather": {
    "significant_wave_height_m": 2.4,
    "wave_direction_deg": 135.0,
    "wave_period_s": 7.2,
    "wind_speed_knots": 22.0,
    "wind_direction_deg": 120.0
  },
  "predictor_mode": "HYBRID_QUANTUM"
}
```

**Response Schema:**
```json
{
  "status": "SUCCESS",
  "fuel_flow_kg_s": 1.1574,
  "daily_fuel_consumption_t_day": 100.0,
  "physics_baseline_t_day": 94.2,
  "quantum_residual_delta_t_day": 5.8,
  "uncertainty_range_t_day": [96.5, 103.5],
  "provenance": {
    "model_type": "Q-KRR + Admiralty Baseline",
    "dataset_anchor": "FuelCast Poseidon Telemetry",
    "timestamp_utc": "2026-10-03T02:50:00Z"
  }
}
```

### 3.2 POST `/api/v1/optimize/fleet`
Executes multi-objective fleet optimization over a set of routes, cargo demands, and candidate vessels.

**Request Schema:**
```json
{
  "scenario_name": "Trans-North-Sea Decarbonization 2026",
  "routes": [
    {
      "route_id": "R-ROT-OSL",
      "origin_port": "Rotterdam (NLRTM)",
      "destination_port": "Oslo (NOOSL)",
      "total_distance_nmi": 680.0,
      "cargo_demand_tonnes": 12500.0,
      "deadline_hours": 48.0,
      "shore_power_available_origin": true,
      "shore_power_available_dest": true
    }
  ],
  "fleet": [
    {
      "vessel_id": "V-01",
      "vessel_name": "Njord Carrier",
      "vessel_type": "ContainerSmall",
      "capacity_tonnes": 15000.0,
      "speed_min_knots": 10.0,
      "speed_max_knots": 20.0,
      "compatible_fuels": ["VLSFO", "Bio-Methanol"],
      "has_shore_power": true
    }
  ],
  "economic_parameters": {
    "fuel_prices_usd_per_tonne": {
      "VLSFO": 720.0,
      "Bio-Methanol": 1650.0
    },
    "shore_power_price_usd_per_kwh": 0.22,
    "carbon_price_usd_per_tco2eq": 85.0
  },
  "algorithm_config": {
    "algorithm": "MO-QPSO",
    "population_size": 40,
    "max_iterations": 80,
    "random_seed": 42
  }
}
```

**Response Schema:**
```json
{
  "status": "FEASIBLE",
  "scenario_name": "Trans-North-Sea Decarbonization 2026",
  "execution_time_seconds": 1.42,
  "pareto_solutions_count": 18,
  "pareto_front": [
    {
      "solution_id": "SOL-01",
      "tradeoff_type": "MIN_EMISSIONS",
      "total_fuel_tonnes": 68.4,
      "total_cost_usd": 124500.0,
      "lifecycle_emissions_tco2eq": 21.8,
      "allocations": [
        {
          "vessel_id": "V-01",
          "route_id": "R-ROT-OSL",
          "fuel_selected": "Bio-Methanol",
          "cruising_speed_knots": 14.8,
          "transit_time_hours": 45.9,
          "shore_power_engaged": true
        }
      ]
    },
    {
      "solution_id": "SOL-02",
      "tradeoff_type": "MIN_COST",
      "total_fuel_tonnes": 48.2,
      "total_cost_usd": 42100.0,
      "lifecycle_emissions_tco2eq": 180.5,
      "allocations": [
        {
          "vessel_id": "V-01",
          "route_id": "R-ROT-OSL",
          "fuel_selected": "VLSFO",
          "cruising_speed_knots": 14.8,
          "transit_time_hours": 45.9,
          "shore_power_engaged": false
        }
      ]
    }
  ],
  "infeasibility_diagnostics": null
}
```

### 3.3 POST `/api/v1/benchmark/solvers`
Executes an impartial, controlled head-to-head comparison between **MO-QPSO**, **NSGA-II**, and **Standard PSO** on the current scenario.

**Response Schema:**
```json
{
  "evaluations_budget_per_solver": 4000,
  "replications": 10,
  "benchmarks": [
    {
      "solver_name": "Quantum-Behaved PSO (MO-QPSO)",
      "mean_hypervolume": 0.884,
      "std_hypervolume": 0.012,
      "mean_spacing_metric": 0.042,
      "mean_convergence_time_s": 1.25,
      "pareto_diversity_count": 24
    },
    {
      "solver_name": "Non-Dominated Sorting GA (NSGA-II)",
      "mean_hypervolume": 0.861,
      "std_hypervolume": 0.019,
      "mean_spacing_metric": 0.068,
      "mean_convergence_time_s": 2.14,
      "pareto_diversity_count": 19
    },
    {
      "solver_name": "Standard Multi-Objective PSO",
      "mean_hypervolume": 0.825,
      "std_hypervolume": 0.031,
      "mean_spacing_metric": 0.089,
      "mean_convergence_time_s": 1.18,
      "pareto_diversity_count": 14
    }
  ]
}
```

---

## 4. User Workflows in the Frontend

1. **Dashboard & Fleet Overview:**
   - Visual cards for all available ships in fleet, showing capacity, compatible fuel engines, maximum design speeds, and current port locations.
2. **Scenario & Route Builder:**
   - Interactive maritime route creator (waypoints, origin-destination distance, departure time, arrival deadline, cargo demand).
   - Metocean weather overlay (real-time or historical forecast fetched via Open-Meteo Marine API).
3. **Multi-Objective Optimization Cockpit:**
   - Parameter adjustment: fuel prices, EU ETS carbon tax ($/tCO2), shore power availability.
   - Solver selection: MO-QPSO vs. NSGA-II vs. PSO Benchmark.
   - Run button triggers live progress animation with real-time SSE stream.
4. **Pareto Frontier Exploration:**
   - 3D / 2D interactive scatter plot of non-dominated solutions (Fuel Mass vs. OPEX vs. WtW GHG Emissions).
   - Clicking any point on the Pareto front updates the vessel schedule, speed profile, fuel selection, and bunker cost breakdown instantaneously.
5. **Infeasibility Modal & Actionable Remediation:**
   - If demand exceeds capacity or deadlines are physically violated, displays a clear amber/red alert modal detailing exact numerical violations and suggesting specific remediation (e.g. increase deadline by 3.2 hours or charter 2,000 additional tonnes).
6. **Audit-Grade Report Generator:**
   - Exports complete, timestamped PDF/JSON reports containing: input parameters, data provenance tags, mathematical equations, algorithm convergence curves, and comparative emission reductions.

---

## 5. Automated Verification & Test Strategy

To guarantee that the platform is robust and scientifically defensible:
1. **Physical Unit Integrity Tests (`test_physics_units.py`):**
   - Asserts that $F_{day}$ to $\dot{m}_f$ conversion satisfies $\dot{m}_f = F_{day} / 86.4 \pm 10^{-7}$.
   - Asserts that higher speed monotonically increases still-water resistance ($V_1 > V_2 \implies P(V_1) > P(V_2)$).
   - Asserts that significant wave height increase produces positive added resistance ($\Delta R_{wave} \ge 0$).
2. **Regulatory Lifecycle Emission Verification (`test_emissions_lca.py`):**
   - Verifies that bio-methanol and green ammonia yields negative/near-zero operational TtW emissions while correctly charging upstream WtT emissions in compliance with IMO MEPC.391(81).
3. **Infeasibility Diagnostic Tests (`test_infeasibility.py`):**
   - Injects impossible constraints (e.g., $T_{deadline} = 1.0\text{ hour}$ for a $600\text{ nmi}$ voyage) and asserts that the API returns HTTP 422 with a structured diagnosis rather than unhandled exceptions or NaN values.
4. **Algorithm Replicability & Determinism (`test_solvers.py`):**
   - Verifies that running MO-QPSO with fixed random seed produces bit-identical Pareto sets across repeated runs.
5. **Leakage Regression Test (`test_leakage_audit.py`):**
   - Validates that the feature preprocessor strictly rejects dataframes containing forbidden leakage columns (`sea_hours`, `distance`, `total_co2`).
