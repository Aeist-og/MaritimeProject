# Engineering Feasibility and Technical Audit Report
**Project:** SIH26138 — Green Fleet Optimization Platform  
**Document:** Deliverable-by-Deliverable Feasibility Assessment  
**Status:** Approved & Baselined  

---

## 1. Feasibility Assessment Matrix

The official SIH26138 problem statement establishes five required deliverables. Below is our engineering feasibility determination under the hackathon delivery timeline:

| S.No | Deliverable | PDF Requirement | Technical Feasibility | Implementation Strategy | Risk & Bounding |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1** | **Fuel Consumption Prediction Model** | Quantum-inspired predictive model for vessel fuel consumption (speed, load, weather, vessel type). | **HIGH (Feasible)** | Classical simulation of Quantum Kernel Ridge Regression (Q-KRR) with ZZ-entangling feature maps, benchmarked against Admiralty baseline, Polynomial Ridge, Random Forest, and LightGBM. | Bounded to FuelCast's 3 vessel types for empirical evaluation; physics-informed scaling for cargo fleet extrapolation. |
| **2** | **Mathematical Optimization Formulation** | Multi-objective model for green fleet deployment (mix, capacity, speed, fuel type; min fuel, cost, emissions; demand, schedule constraints). | **HIGH (Feasible)** | Formulated as a Mixed-Integer Non-Linear Multi-Objective Optimization Problem (MINLP-MOOP) with exact physical and regulatory constraints. | Solved via metaheuristics; non-linear resistance curves make exact global MILP relaxation computationally prohibitive for large networks. |
| **3** | **Quantum-Inspired Optimization Algorithm** | Core metaheuristic engine with quantum encoding and quantum update mechanisms. | **HIGH (Feasible)** | Multi-Objective Quantum-behaved Particle Swarm Optimization (MO-QPSO) with Delta-potential wavefunctions and Quantum-Inspired Evolutionary Algorithm (QIEA) Q-bit rotation gates. | Simulated on classical CPU/GPU. No physical quantum hardware claims. Fair benchmark against NSGA-II under identical evaluation budgets. |
| **4** | **Software Platform / Decision Support System** | End-to-end implementable system (UI/API, scenario simulation, allocation visualization, report generation). | **HIGH (Feasible)** | FastAPI Python backend + React/Vite modern frontend with Vanilla CSS design system, interactive 3D Pareto scatter, route maps, and PDF/JSON export. | Real-time SSE streaming for optimization iterations; responsive glassmorphic UI. |
| **5** | **Demonstration** | Complete technical real or simulated large-scale scenario with implementation guide and experimental results. | **HIGH (Feasible)** | Dual-scenario validation: (1) Real FuelCast voyage hindcast (*Poseidon* cruise route), and (2) Scaled commercial multi-port cargo fleet scenario (10 vessels, 4 North Sea / Baltic routes, alternative fuels). | Real sensor replay for FuelCast hindcast; verified simulation for multi-port cargo fleet. |

---

## 2. Deep-Dive Feasibility by Component

### 2.1 Fuel Consumption Prediction Feasibility
* **Data Access:** The FuelCast dataset (`krohnedigital/FuelCast`) is hosted on Hugging Face in standard Apache Parquet format. Python libraries (`pyarrow`, `pandas`, `fastparquet`) can read it directly.
* **Quantum-Inspired Model Feasibility:** Simulating parameterized quantum feature maps (such as an 8-qubit ZZ-feature map) on a classical processor requires computing $2^8 = 256$-dimensional state vectors or analytic kernel matrices $K_{i,j} = |\langle \psi(\mathbf{x}_i) | \psi(\mathbf{x}_j) \rangle|^2$. For datasets of $N \sim 5,000$ points, computing the kernel matrix takes $< 15$ seconds on a modern multi-core CPU. This makes Q-KRR 100% reproducible and fast enough for interactive demonstration.
* **Validation Rigor:** Chronological train/validation/test splits and Leave-One-Vessel-Out (LOVO) cross-validation are trivial to implement in Python via `scikit-learn` custom index splitters.

### 2.2 Operations Research & Algorithm Feasibility
* **Problem Complexity:** Fleet deployment with continuous speed optimization and discrete vessel-to-route assignment is NP-hard. Classical exact solvers (CPLEX, Gurobi) struggle when non-linear hydrodynamic resistance curves $P \propto V^3$ and wave added resistance $\Delta R \propto H_s^2$ are embedded directly into continuous time-distance equations.
* **Metaheuristic Feasibility:** Multi-objective metaheuristics (MO-QPSO and NSGA-II) evaluate the non-linear objective functions directly without requiring artificial linearization.
* **Runtime Feasibility:** A swarm of 40 particles running for 80 iterations requires $40 \times 80 = 3,200$ function evaluations. Vectorized in NumPy, 3,200 evaluations execute in **under 1.5 seconds**, enabling instantaneous user interaction in the web UI.

### 2.3 Metocean API Integration Feasibility
* **Open-Meteo Marine API:** High-availability REST endpoint that requires zero API keys, supports automated CORS requests, and returns hourly wave height, wave direction, wave period, and wind speed in standard JSON format.
* **Fallback Strategy:** The backend caches representative metocean snapshots (calm, moderate sea state, storm condition) so the platform functions seamlessly even in offline or air-gapped demo environments.

### 2.4 Software Platform & Visualization Feasibility
* **Backend:** FastAPI provides automatic OpenAPI/Swagger documentation, native Pydantic validation, and high-speed async request handling.
* **Frontend:** A standalone React single-page application built with Vite compiles in under 3 seconds, communicates with FastAPI via standard REST endpoints, and renders 2D/3D Pareto frontiers, route maps, and emission bar charts with zero external runtime dependencies.

---

## 3. Scope Boundaries & What Will NOT Be Built

To guarantee delivery of a serious, bug-free, scientifically defensible platform:
1. **No Physical QPU Compilation:** We will not attempt to compile circuits to real IBM Quantum or D-Wave physical hardware over the cloud during the live demo (which would introduce external queue delays of 10–60 minutes and high failure rates). All quantum principles are executed via classical simulation.
2. **No Fake "Live Satellite Tracking":** We will not display fake moving ship icons claiming to be live satellite radar. The UI will clearly state whether a voyage is replaying historical FuelCast telemetry or running an optimized dispatch scenario.
3. **No Unbounded Global Routing:** Route waypoints are drawn from established maritime shipping corridors (e.g. Rotterdam–Oslo, Singapore–Shanghai, Hamburg–Gothenburg), avoiding complex shallow-water bathymetric obstacle avoidance algorithms that are outside the scope of fleet green dispatch.
