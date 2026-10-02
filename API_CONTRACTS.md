# Canonical API Contracts and Schemas
**Project ID:** SIH26138  
**Document:** Canonical REST API Contracts & Interface Definitions  
**Authority:** Lead Engineering Orchestrator  
**Status:** Approved & Canonical  
**Version:** 1.0.0  
**Last Updated:** 2026-10-03  

---

## 1. Global API Standards

- **Base URL:** `http://localhost:8000/api/v1`
- **Serialization:** Strict JSON (UTF-8) with Pydantic v2 validation.
- **Physical Standards:** Metric tonnes ($\text{t}$), kilograms per second ($\text{kg/s}$), nautical miles ($\text{nmi}$), knots ($\text{kn}$), degrees ($^\circ$), and USD ($\$$).
- **Error Standard:** RFC 7807 Problem Details compliant JSON errors.
- **Streaming Standard:** W3C Server-Sent Events (`text/event-stream`).

---

## 2. Shared Sub-Schemas

### 2.1 Metocean Weather Vector (`WeatherCondition`)
```json
{
  "type": "object",
  "required": ["wave_height_m", "wave_direction_deg", "wave_period_s", "wind_speed_knots", "wind_direction_deg"],
  "properties": {
    "wave_height_m": { "type": "number", "minimum": 0.0, "maximum": 25.0, "description": "Significant wave height (m)" },
    "wave_direction_deg": { "type": "number", "minimum": 0.0, "maximum": 360.0, "description": "Wave propagation direction (True North)" },
    "wave_period_s": { "type": "number", "minimum": 1.0, "maximum": 30.0, "description": "Mean wave period (seconds)" },
    "wind_speed_knots": { "type": "number", "minimum": 0.0, "maximum": 120.0, "description": "Wind speed at 10m height (knots)" },
    "wind_direction_deg": { "type": "number", "minimum": 0.0, "maximum": 360.0, "description": "Wind origin direction (True North)" }
  }
}
```

### 2.2 Provenance Metadata (`ProvenanceBlock`)
```json
{
  "type": "object",
  "required": ["data_classification", "model_anchor", "regulatory_source", "timestamp_utc"],
  "properties": {
    "data_classification": { "type": "string", "enum": ["MEASURED_TELEMETRY", "REGULATORY_STATUTE", "METOCEAN_API", "MARKET_BENCHMARK", "SIMULATED_SCENARIO"] },
    "model_anchor": { "type": "string" },
    "regulatory_source": { "type": "string" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  }
}
```

---

## 3. Core REST Endpoints

### 3.1 POST `/api/v1/predict/fuel`
Predicts instantaneous fuel mass flow rate ($\text{kg/s}$) and steady-state daily fuel consumption ($\text{t/day}$) for a candidate vessel state.

#### Request Payload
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

#### Response Payload (HTTP 200)
```json
{
  "status": "SUCCESS",
  "vessel_id": "V-POS-01",
  "fuel_flow_kg_s": 1.1574,
  "daily_fuel_consumption_t_day": 100.0,
  "physics_baseline_t_day": 94.2,
  "quantum_residual_delta_t_day": 5.8,
  "uncertainty_interval_t_day": [96.5, 103.5],
  "provenance": {
    "data_classification": "MEASURED_TELEMETRY",
    "model_anchor": "FuelCast Poseidon Q-KRR Residual Model",
    "regulatory_source": "Admiralty Hydrodynamic Formulation",
    "timestamp_utc": "2026-10-03T02:55:00Z"
  }
}
```

---

### 3.2 POST `/api/v1/optimize/fleet`
Executes multi-objective fleet deployment optimization across specified routes and vessel candidate sets.

#### Request Payload
```json
{
  "scenario_name": "Trans-North-Sea Decarbonization 2026",
  "routes": [
    {
      "route_id": "R-ROT-OSL",
      "origin_port": "NLRTM",
      "dest_port": "NOOSL",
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
      "has_shore_power": true,
      "aux_power_kw": 450.0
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

#### Feasible Response Payload (HTTP 200)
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
  "infeasibility_diagnostics": null,
  "provenance": {
    "data_classification": "SIMULATED_SCENARIO",
    "model_anchor": "Delta-Potential MO-QPSO Engine",
    "regulatory_source": "IMO MEPC.391(81) WtW Emission Factors",
    "timestamp_utc": "2026-10-03T02:55:00Z"
  }
}
```

#### Infeasible Response Payload (HTTP 422 Unprocessable Entity)
```json
{
  "status": "INFEASIBLE",
  "scenario_name": "Trans-North-Sea Decarbonization 2026",
  "execution_time_seconds": 0.04,
  "pareto_solutions_count": 0,
  "pareto_front": [],
  "infeasibility_diagnostics": {
    "violation_type": "CAPACITY_AND_DEADLINE_DEFICIT",
    "issues": [
      {
        "code": "SCHEDULE_VIOLATION",
        "route_id": "R-ROT-OSL",
        "description": "Route R-ROT-OSL requires minimum 34.0 hours transit time at maximum speed 20.0 knots, exceeding deadline of 30.0 hours."
      },
      {
        "code": "CAPACITY_DEFICIT",
        "route_id": "R-ROT-OSL",
        "description": "Cargo demand 20,000 tonnes exceeds total available fleet capacity 15,000 tonnes by 5,000 tonnes."
      }
    ],
    "remediation_guidance": "Increase arrival deadline by at least 4.0 hours and charter 1 additional vessel with minimum 5,000 tonnes capacity."
  }
}
```

---

### 3.3 GET `/api/v1/optimize/stream` (SSE Live Optimization Progress)
* **Response Header:** `Content-Type: text/event-stream`
* **Event Format:**
```
event: progress
data: {"iteration": 25, "max_iterations": 80, "current_hypervolume": 0.812, "non_dominated_count": 14}

event: complete
data: {"status": "SUCCESS", "total_evaluations": 3200, "final_hypervolume": 0.884}
```

---

### 3.4 POST `/api/v1/benchmark/solvers`
Executes controlled head-to-head comparison between **MO-QPSO**, **NSGA-II**, and **Standard PSO** on the submitted scenario under identical computational budgets (4,000 evaluations across 10 random seeds).

#### Response Payload (HTTP 200)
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
