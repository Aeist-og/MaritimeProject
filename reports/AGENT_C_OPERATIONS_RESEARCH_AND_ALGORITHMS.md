# Agent C: Operations Research and Algorithm Research Report
**Project:** SIH26138 — Quantum-Inspired Fuel Consumption Prediction and Green Fleet Optimization  
**Role:** Operations Research and Algorithm Researcher  
**Date:** 2026-10-03  
**Status:** Complete — Decision Ready

---

## 1. Executive Summary

This report establishes the complete mathematical formulation and algorithmic architecture for **Green Fleet Deployment and Routing**, directly addressing **Deliverables 2 & 3** of SIH26138:
- **Deliverable 2:** Multi-objective optimization model for green fleet deployment.
- **Deliverable 3:** Quantum-inspired optimization metaheuristic engine with explicit encoding schemes and quantum update mechanisms.

### Critical Engineering Boundaries
1. **Classical vs. Quantum Reality:** "Quantum-inspired" algorithms are **classical algorithms running on standard CPUs/GPUs** that emulate quantum dynamics (such as state probability superposition, quantum rotation gates, and tunneling through delta-potential barriers). They do **not** require physical quantum processing units (QPUs).
2. **Honest Scientific Claims:** We make **no claim of quantum supremacy or guaranteed superior convergence** prior to empirical benchmarking. The algorithm will be subjected to strict, identical computational budget tests against state-of-the-art classical solvers (NSGA-II, Scipy/PuLP MILP).

---

## 2. Mathematical Optimization Formulation

### 2.1 Sets and Indices
- $v \in \mathcal{V} = \{1, 2, \dots, |\mathcal{V}|\}$: Set of candidate vessels in the fleet.
- $r \in \mathcal{R} = \{1, 2, \dots, |\mathcal{R}|\}$: Set of cargo transport routes / voyages.
- $s \in \mathcal{S}_r = \{1, \dots, N_r\}$: Route segments (legs) along route $r$, each characterized by distance $D_{r,s}$ [nautical miles] and local metocean conditions $W_{r,s} = (H_{s}, \theta_{wave}, V_{wind}, \dots)$.
- $f \in \mathcal{F} = \{\text{VLSFO}, \text{MGO}, \text{LNG}, \text{Methanol}, \text{Bio-Methanol}, \text{Ammonia}, \text{Hydrogen}\}$: Candidate marine fuel options.
- $p \in \mathcal{P}_r$: Ports of call on route $r$ with shore power (cold ironing) availability $\sigma_p \in \{0, 1\}$.

### 2.2 Parameters
- $Q_r$: Cargo demand to transport on route $r$ [metric tonnes or TEU].
- $Cap_v$: Deadweight / Cargo carrying capacity of vessel $v$ [metric tonnes or TEU].
- $T_{r}^{deadline}$: Maximum allowable arrival time window / schedule deadline for route $r$ [hours].
- $D_{r,s}$: Nautical distance of segment $s$ on route $r$ [nautical miles].
- $V_{v}^{min}, V_{v}^{max}$: Safe operational speed limits for vessel $v$ [knots].
- $\mathcal{F}_v \subseteq \mathcal{F}$: Allowed fuels for vessel $v$ (fuel engine/tank compatibility).
- $P_{f}$: Unit price of fuel $f$ [USD / metric tonne].
- $P_{shore}$: Industrial shore electricity price [USD / kWh].
- $EF_{wtw, f}$: Lifecycle Well-to-Wake GHG emission factor for fuel $f$ [metric tonnes $\text{CO}_2\text{eq}$ / metric tonne fuel] from IMO MEPC.391(81).
- $EF_{shore}$: Shore power grid emission factor [metric tonnes $\text{CO}_2\text{eq}$ / kWh].
- $C_{carbon}$: Carbon regulatory price (EU ETS / IMO levy proxy) [USD / tonne $\text{CO}_2\text{eq}$].
- $T_{port, v, p}$: Required laytime in port $p$ for vessel $v$ [hours].
- $P_{aux, v}$: Auxiliary electrical hotel load in port [kW].

### 2.3 Decision Variables
1. **Fleet Allocation (Binary):**
   $$x_{v, r} \in \{0, 1\} \quad \forall v \in \mathcal{V}, r \in \mathcal{R}$$
   ($x_{v,r} = 1$ if vessel $v$ is assigned to service route $r$, 0 otherwise).
2. **Cruising Speed Profile (Continuous):**
   $$v_{v, r, s} \in [V_v^{min}, V_v^{max}] \quad \forall v \in \mathcal{V}, r \in \mathcal{R}, s \in \mathcal{S}_r$$
   (Operational speed chosen for vessel $v$ on leg $s$ of route $r$).
3. **Fuel Selection (Discrete / Binary):**
   $$u_{v, f} \in \{0, 1\} \quad \forall v \in \mathcal{V}, f \in \mathcal{F}_v \quad \text{s.t.} \sum_{f \in \mathcal{F}_v} u_{v, f} = 1$$
   (Primary fuel selected for vessel $v$).
4. **Shore Power Engagement (Binary):**
   $$y_{v, r, p} \in \{0, 1\} \quad \forall v \in \mathcal{V}, r \in \mathcal{R}, p \in \mathcal{P}_r$$
   ($y_{v,r,p} = 1$ if cold ironing is connected while at berth).

---

## 3. Objective Functions

The platform optimizes a tri-objective vector $\mathbf{F}(\mathbf{x}, \mathbf{v}, \mathbf{u}, \mathbf{y}) = [f_1, f_2, f_3]^T$:

### Objective 1: Minimize Total Energy / Fuel Consumption ($f_1$)
Total fuel mass consumed across the fleet:
$$f_1 = \sum_{r \in \mathcal{R}} \sum_{v \in \mathcal{V}} x_{v, r} \sum_{s \in \mathcal{S}_r} F_{day}\left(V_{v,r,s}, \text{Load}_v, W_{r,s}, \text{Type}_v\right) \times \left( \frac{D_{r,s}}{24 \cdot V_{v,r,s}} \right) \quad [\text{metric tonnes}]$$

*(Normalized to standard energy equivalents $\text{GJ}$ when multi-fuel fleets are compared, using fuel Lower Heating Values: $LHV_f \times m_f$).*

### Objective 2: Minimize Total Operational Cost ($f_2$)
Total OPEX encompassing bunker costs, shore electricity, port charges, and carbon tax:
$$f_2 = \text{Cost}_{bunker} + \text{Cost}_{shore} + \text{Cost}_{carbon} \quad [\text{USD}]$$

Where:
$$\text{Cost}_{bunker} = \sum_{v \in \mathcal{V}} \sum_{f \in \mathcal{F}} u_{v, f} \cdot P_f \cdot \text{TotalFuel}_{v, f}$$
$$\text{Cost}_{shore} = \sum_{r \in \mathcal{R}} \sum_{v \in \mathcal{V}} x_{v, r} \sum_{p \in \mathcal{P}_r} y_{v, r, p} \cdot \left( T_{port, v, p} \cdot P_{aux, v} \right) \cdot P_{shore}$$
$$\text{Cost}_{carbon} = C_{carbon} \times \text{TotalGHG}_{wtw}$$

### Objective 3: Minimize Lifecycle Well-to-Wake GHG Emissions ($f_3$)
Total WtW GHG footprint:
$$f_3 = \sum_{v \in \mathcal{V}} \sum_{f \in \mathcal{F}} u_{v, f} \cdot EF_{wtw, f} \cdot \text{TotalFuel}_{v, f} + \sum_{r, v, p} x_{v,r} y_{v,r,p} \left( T_{port, v, p} \cdot P_{aux, v} \right) EF_{shore} \quad [\text{tCO}_2\text{eq}]$$

---

## 4. Constraints & Infeasibility Handling

### 4.1 Strict Constraints
1. **Cargo Demand Satisfaction:**
   $$\sum_{v \in \mathcal{V}} x_{v, r} \cdot Cap_v \ge Q_r \quad \forall r \in \mathcal{R}$$
2. **Vessel Single-Assignment Availability:**
   $$\sum_{r \in \mathcal{R}} x_{v, r} \le 1 \quad \forall v \in \mathcal{V}$$
3. **Schedule & Arrival Time Window Constraints:**
   $$T_{transit}(v, r) = \sum_{s \in \mathcal{S}_r} \frac{D_{r, s}}{V_{v, r, s}} + \sum_{p \in \mathcal{P}_r} T_{port, v, p} \le T_{r}^{deadline} \quad \forall r \in \mathcal{R}, \forall v \text{ with } x_{v, r} = 1$$
4. **Engine & Fuel Tank Compatibility:**
   $$u_{v, f} = 0 \quad \forall f \notin \mathcal{F}_v$$
5. **Shore Power Compatibility:**
   $$y_{v, r, p} \le \sigma_p \cdot \text{HasColdIroning}_v \quad \forall v, r, p$$
6. **Speed Limits:**
   $$V_v^{min} \le V_{v, r, s} \le V_v^{max} \quad \forall v, r, s$$

### 4.2 Infeasibility Diagnostics
When user inputs generate a scenario with no mathematically admissible solution, the system must not crash or output garbage numbers. It triggers the **Infeasibility Diagnostics Module**:
- **Diagnosis A (Capacity Deficit):** If $\sum_{v \in \mathcal{V}} Cap_v < \sum_{r} Q_r$, flag:
  `INFEASIBLE: Total available fleet capacity (Cap_total t) is strictly less than aggregate demand (Q_total t). Additional tonnage or charter required.`
- **Diagnosis B (Schedule Physical Impossibility):** If $\sum_{s} \frac{D_{r,s}}{V_{max}} + \sum T_{port} > T_r^{deadline}$, flag:
  `INFEASIBLE: Route {r} cannot be completed within {T_deadline} hours even at maximum design speed {V_max} knots. Minimum physical transit time is {T_min} hours.`
- **Diagnosis C (Bunkering Incompatibility):** If route requires alternative fuel $f$ but zero assigned vessels have compatible fuel systems $\mathcal{F}_v$.

---

## 5. Quantum-Inspired Metaheuristic Engine

To satisfy **Deliverable 3**, we implement a **Quantum-behaved Particle Swarm Optimization (QPSO)** combined with a **Quantum-Inspired Evolutionary Algorithm (QIEA)** encoding scheme.

### 5.1 Theoretical Foundation
In classical PSO, particles have positions and velocities in Newtonian space. In **QPSO** (Sun, Feng, Xu, 2004), the particle's state is modeled by a quantum wavefunction $\psi(x)$ in a delta-potential well centered at the local attractor $p_{i,j}$.

According to quantum mechanics, the probability density of particle $i$ appearing at coordinate $j$ is:
$$Q(x_{i,j}) = |\psi(x_{i,j})|^2 = \frac{1}{L_{i,j}} \exp\left(-\frac{2|x_{i,j} - p_{i,j}|}{L_{i,j}}\right)$$

Where $L_{i,j}$ is the characteristic length of the potential well. Using the Monte Carlo inverse transform method:
$$x_{i,j}(t+1) = p_{i,j}(t) \pm \beta \cdot |mbest_j(t) - x_{i,j}(t)| \cdot \ln\left(\frac{1}{u}\right)$$

Where:
- $u \sim \mathcal{U}(0, 1)$ is a uniform random variable.
- $\beta$ is the **Contraction-Expansion (CE) coefficient**, dynamically scheduled:
  $$\beta(t) = \beta_{max} - \frac{t}{T_{max}}(\beta_{max} - \beta_{min})$$
  (Typically $\beta_{max} = 1.0, \beta_{min} = 0.5$).
- $mbest(t)$ is the **mean best position** across all swarm particles:
  $$mbest(t) = \frac{1}{N_{pop}} \sum_{i=1}^{N_{pop}} p_{best, i}(t)$$
- $p_{i,j}(t)$ is the stochastic local attractor balancing personal best and global best:
  $$p_{i,j}(t) = \phi_j \cdot p_{best, i, j}(t) + (1 - \phi_j) \cdot g_{best, j}(t), \quad \phi_j \sim \mathcal{U}(0, 1)$$

### 5.2 Fleet Decision Encoding Scheme
For a problem with $|\mathcal{V}|$ vessels, $|\mathcal{R}|$ routes, and $N_{seg}$ legs per route:
- Particle vector $\mathbf{X}_i$ is represented as a hybrid quantum chromosome:
  1. **Continuous Segment ($\mathbf{X}_i^{speed}$):** Real-valued coordinates mapped through sigmoid/clipping to speed ranges $[V_{v}^{min}, V_{v}^{max}]$.
  2. **Discrete Segment ($\mathbf{X}_i^{alloc}$):** Decoded using **Q-bit Probability Amplitudes**:
     $$|q_k\rangle = \begin{bmatrix} \cos(\theta_k) \\ \sin(\theta_k) \end{bmatrix}$$
     Where $|\cos(\theta_k)|^2$ represents the probability of assigning vessel $v$ to route $r$.
  3. **Quantum Rotation Gate Update:**
     $$\begin{bmatrix} \cos(\theta_k(t+1)) \\ \sin(\theta_k(t+1)) \end{bmatrix} = \begin{bmatrix} \cos(\Delta \theta_k) & -\sin(\Delta \theta_k) \\ \sin(\Delta \theta_k) & \cos(\Delta \theta_k) \end{bmatrix} \begin{bmatrix} \cos(\theta_k(t)) \\ \sin(\theta_k(t)) \end{bmatrix}$$
     Where rotation angle $\Delta \theta_k = S(\alpha_k, \beta_k) \cdot \Delta \theta_{base}$ is determined by lookup relative to Pareto non-dominated solutions.

### 5.3 Multi-Objective Pareto Handling (MO-QPSO)
- **External Archive:** An elitist non-dominated archive $\mathcal{A}$ stores Pareto-optimal vectors.
- **Leader Selection:** Global best $g_{best}$ is sampled from the archive using a roulette-wheel selection weighted inversely by crowding distance (preserving diversity across the Pareto trade-off surface).

---

## 6. Benchmarking Protocol against Conventional Methods

To satisfy the explicit mandate: *"Benchmark the proposed quantum-inspired approach against conventional prediction and optimization methods in terms of accuracy, convergence speed, solution quality, and scalability"*:

### 6.1 Competing Baseline Solvers
1. **Baseline 1:** Multi-Objective Genetic Algorithm (**NSGA-II**) with simulated binary crossover (SBX) and polynomial mutation.
2. **Baseline 2:** Classical Particle Swarm Optimization (**Standard PSO**) with inertia weight $w$ and acceleration coefficients $c_1, c_2$.
3. **Baseline 3:** Commercial / Open-Source Mixed Integer Linear/Nonlinear Programming (**MILP/MINLP**) via PuLP/SciPy (for linearized scalarized versions).

### 6.2 Controlled Experimental Conditions
- **Function Evaluation Parity:** Exactly identical budget of objective evaluations (e.g., $N_{pop} = 50$, $T_{max} = 100 \implies 5,000$ evaluations).
- **Statistical Replication:** Minimum 10 independent runs with distinct seeds ($s \in \{101, 102, \dots, 110\}$).
- **Evaluation Metrics:**
  1. **Hypervolume (HV):** Volume of objective space dominated by the obtained Pareto front relative to reference point $[f_1^{ref}, f_2^{ref}, f_3^{ref}]$. Higher is strictly better.
  2. **Inverted Generational Distance (IGD):** Distance from true/reference Pareto front to algorithm front. Lower is strictly better.
  3. **Spacing Metric ($S$):** Measures uniformity of solution distribution along the front.
  4. **Convergence Curve:** Hypervolume vs. evaluation count (demonstrating convergence rate in seconds and iterations).
  5. **Execution Latency:** Wall-clock computation time to convergence (seconds).
