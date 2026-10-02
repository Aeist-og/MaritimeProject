# Mathematical Formulation: Green Fleet Optimization and Quantum-Inspired Algorithms
**Project:** SIH26138 — Green Fleet Optimization Platform  
**Document:** Mathematical Model and Algorithmic Specifications  
**Status:** Approved & Baselined  

---

## 1. Problem Formulation: Fleet Deployment and Multi-Fuel Speed Optimization

The Green Fleet Optimization problem is formulated as a Mixed-Integer Non-Linear Multi-Objective Optimization Problem (**MINLP-MOOP**).

### 1.1 Sets and Indices
- $v \in \mathcal{V} = \{1, 2, \dots, V\}$: Set of available vessels in the fleet.
- $r \in \mathcal{R} = \{1, 2, \dots, R\}$: Set of commercial transport routes.
- $s \in \mathcal{S}_r = \{1, 2, \dots, S_r\}$: Ordered set of route legs (segments) on route $r$.
- $f \in \mathcal{F} = \{\text{VLSFO}, \text{MGO}, \text{LNG}, \text{Methanol}, \text{Bio-Methanol}, \text{Ammonia}, \text{Hydrogen}\}$: Candidate fuel options.
- $p \in \mathcal{P}_r$: Ports of call on route $r$ (origin, intermediate, and destination ports).

### 1.2 Deterministic Parameters
- $Q_r$: Cargo demand to be fulfilled on route $r$ [metric tonnes or TEU].
- $Cap_v$: Deadweight / Cargo carrying capacity of vessel $v$ [metric tonnes or TEU].
- $D_{r,s}$: Nautical distance of segment $s$ on route $r$ [nautical miles].
- $T_{r}^{deadline}$: Maximum allowable arrival time window for route $r$ [hours].
- $V_v^{min}, V_v^{max}$: Safe operational minimum and maximum speed limits for vessel $v$ [knots].
- $\mathcal{F}_v \subseteq \mathcal{F}$: Allowed fuels for vessel $v$ based on engine and bunker tank compatibility.
- $P_f$: Unit price of fuel $f$ [USD / metric tonne].
- $P_{shore}$: Tariff for high-voltage shore electrical connection [USD / kWh].
- $C_{carbon}$: Carbon price (EU ETS allowance or IMO carbon levy proxy) [USD / tonne $\text{CO}_2\text{eq}$].
- $EF_{wtw, f}$: Lifecycle Well-to-Wake GHG emission factor for fuel $f$ [metric tonnes $\text{CO}_2\text{eq}$ / tonne fuel] from IMO MEPC.391(81).
- $EF_{shore}$: Shore power grid emission factor [metric tonnes $\text{CO}_2\text{eq}$ / kWh].
- $T_{port, v, p}$: Expected laytime in port $p$ for cargo operations and maneuvering [hours].
- $P_{aux, v}$: Auxiliary electrical hotel load while berthed [kW].
- $\sigma_p \in \{0, 1\}$: Shore power availability indicator at port $p$.
- $\mathbf{W}_{r,s} = (H_{s}, \theta_{wave}, V_{wind}, \theta_{wind})$: Forecasted metocean vector for segment $s$ of route $r$.

### 1.3 Decision Variables
1. **Fleet Allocation Matrix (Binary):**
   $$x_{v, r} \in \{0, 1\} \quad \forall v \in \mathcal{V}, r \in \mathcal{R}$$
   ($x_{v,r} = 1$ if vessel $v$ is deployed on route $r$; 0 otherwise).

2. **Cruising Speed Vector (Continuous):**
   $$v_{v, r, s} \in [V_v^{min}, V_v^{max}] \quad \forall v \in \mathcal{V}, r \in \mathcal{R}, s \in \mathcal{S}_r$$
   (Operational speed maintained by vessel $v$ along leg $s$ of route $r$).

3. **Fuel Selection Matrix (Binary):**
   $$u_{v, f} \in \{0, 1\} \quad \forall v \in \mathcal{V}, f \in \mathcal{F}_v$$
   ($u_{v,f} = 1$ if fuel $f$ is selected as primary fuel for vessel $v$).

4. **Cold Ironing / Shore Power Engagement (Binary):**
   $$y_{v, r, p} \in \{0, 1\} \quad \forall v \in \mathcal{V}, r \in \mathcal{R}, p \in \mathcal{P}_r$$
   ($y_{v,r,p} = 1$ if vessel $v$ connects to port shore power at berth $p$).

---

## 2. Objective Functions

The problem simultaneously minimizes three conflicting objectives:

$$\min_{\mathbf{x}, \mathbf{v}, \mathbf{u}, \mathbf{y}} \mathbf{F} = \begin{bmatrix} f_1(\mathbf{x}, \mathbf{v}, \mathbf{u}) \\ f_2(\mathbf{x}, \mathbf{v}, \mathbf{u}, \mathbf{y}) \\ f_3(\mathbf{x}, \mathbf{v}, \mathbf{u}, \mathbf{y}) \end{bmatrix}$$

### 2.1 Objective 1: Total Fuel / Energy Consumption ($f_1$)
For a given vessel $v$ sailing on segment $s$ at speed $v_{v,r,s}$ under weather $\mathbf{W}_{r,s}$, daily fuel consumption $F_{day}$ is calculated by the hybrid prediction model.
The total voyage fuel consumed across the entire fleet is:

$$f_1 = \sum_{r \in \mathcal{R}} \sum_{v \in \mathcal{V}} x_{v, r} \sum_{s \in \mathcal{S}_r} F_{day}\left(v_{v,r,s}, \text{Load}_v, \mathbf{W}_{r,s}, \text{Type}_v\right) \times \left( \frac{D_{r,s}}{24 \cdot v_{v,r,s}} \right) \quad [\text{metric tonnes}]$$

*(When comparing heterogeneous fuels, $f_1$ is converted to total net energy input in Gigajoules: $E_{total} = \sum_{v, f} \text{Fuel}_{v, f} \times LHV_f$).*

### 2.2 Objective 2: Total Operational Cost ($f_2$)
Total OPEX incorporates bunkering procurement, shore power electricity charges, and carbon tax liabilities:

$$f_2 = \text{Cost}_{bunker} + \text{Cost}_{shore} + \text{Cost}_{carbon} \quad [\text{USD}]$$

Where:
$$\text{Cost}_{bunker} = \sum_{v \in \mathcal{V}} \sum_{f \in \mathcal{F}_v} u_{v, f} \cdot P_f \cdot \left[ \sum_{r \in \mathcal{R}} x_{v, r} \sum_{s \in \mathcal{S}_r} F_{day}(v_{v,r,s}, \dots) \frac{D_{r,s}}{24 \cdot v_{v,r,s}} \right]$$
$$\text{Cost}_{shore} = \sum_{r \in \mathcal{R}} \sum_{v \in \mathcal{V}} x_{v, r} \sum_{p \in \mathcal{P}_r} y_{v, r, p} \cdot \left( T_{port, v, p} \cdot P_{aux, v} \right) \cdot P_{shore}$$
$$\text{Cost}_{carbon} = C_{carbon} \times f_3$$

### 2.3 Objective 3: Lifecycle Well-to-Wake GHG Emissions ($f_3$)
Total lifecycle greenhouse gas emissions encompassing both supply chain (Well-to-Tank) and onboard combustion (Tank-to-Wake) in accordance with IMO MEPC.391(81):

$$f_3 = \sum_{v \in \mathcal{V}} \sum_{f \in \mathcal{F}_v} u_{v, f} \cdot EF_{wtw, f} \cdot \text{TotalFuel}_{v, f} + \sum_{r \in \mathcal{R}} \sum_{v \in \mathcal{V}} x_{v, r} \sum_{p \in \mathcal{P}_r} y_{v, r, p} \left( T_{port, v, p} \cdot P_{aux, v} \right) EF_{shore} \quad [\text{tCO}_2\text{eq}]$$

---

## 3. Operational Constraints

1. **Cargo Demand Satisfaction:**
   $$\sum_{v \in \mathcal{V}} x_{v, r} \cdot Cap_v \ge Q_r \quad \forall r \in \mathcal{R}$$
   (Assigned vessels on route $r$ must collectively satisfy total cargo volume).

2. **Vessel Single-Route Assignment:**
   $$\sum_{r \in \mathcal{R}} x_{v, r} \le 1 \quad \forall v \in \mathcal{V}$$
   (Each vessel may be deployed on at most one route in the planning horizon).

3. **Schedule & Arrival Time Window Constraints:**
   $$T_{transit}(v, r) = \sum_{s \in \mathcal{S}_r} \frac{D_{r, s}}{v_{v, r, s}} + \sum_{p \in \mathcal{P}_r} T_{port, v, p} \le T_{r}^{deadline} \quad \forall r \in \mathcal{R}, \forall v \text{ s.t. } x_{v, r} = 1$$

4. **Fuel Exclusivity and Engine Compatibility:**
   $$\sum_{f \in \mathcal{F}_v} u_{v, f} = 1 \quad \forall v \in \mathcal{V}$$
   $$u_{v, f} = 0 \quad \forall f \notin \mathcal{F}_v$$

5. **Cold Ironing Technical Feasibility:**
   $$y_{v, r, p} \le \sigma_p \cdot \text{HasShorePower}_v \quad \forall v \in \mathcal{V}, r \in \mathcal{R}, p \in \mathcal{P}_r$$

6. **Speed Bounds:**
   $$V_v^{min} \le v_{v, r, s} \le V_v^{max} \quad \forall v, r, s$$

---

## 4. Infeasibility Diagnostic Formulations

When no admissible point exists in the constraint set $\Omega$, the solver triggers the Infeasibility Engine:

$$\text{Slack}_{capacity}(r) = \max\left(0, Q_r - \sum_{v \in \mathcal{V}} x_{v, r} Cap_v\right)$$
$$\text{Slack}_{schedule}(v, r) = \max\left(0, \sum_{s \in \mathcal{S}_r} \frac{D_{r,s}}{V_v^{max}} + \sum_{p} T_{port} - T_r^{deadline}\right)$$

If $\text{Slack}_{capacity}(r) > 0$, the platform outputs an explicit diagnostic:  
`INFEASIBILITY TYPE 1: Cargo capacity deficit on route {r}. Demand is {Q_r} t, but maximum deployable capacity is {Cap_avail} t.`

If $\text{Slack}_{schedule}(v, r) > 0$, the platform outputs:  
`INFEASIBILITY TYPE 2: Deadline violation on route {r}. Minimum physical transit time at maximum speed {V_max} kn is {T_min} h, exceeding deadline of {T_deadline} h.`

---

## 5. Quantum-Inspired Metaheuristic Algorithms

### 5.1 Multi-Objective Quantum-behaved Particle Swarm Optimization (MO-QPSO)
In classical PSO, particles follow Newtonian trajectories with position $\mathbf{x}$ and velocity $\mathbf{v}$. In QPSO, particles exist in a quantum state characterized by a wavefunction $\psi(\mathbf{x})$ centered in a 1-dimensional delta-potential well at local attractor $\mathbf{p}_i$.

1. **Local Attractor Formulation:**
   $$\mathbf{p}_{i, j}(t) = \phi_j \cdot \mathbf{p}_{best, i, j}(t) + (1 - \phi_j) \cdot \mathbf{g}_{best, j}(t), \quad \phi_j \sim \mathcal{U}(0, 1)$$

2. **Mean Best Position ($mbest$):**
   $$\mathbf{mbest}(t) = \frac{1}{N_{pop}} \sum_{i=1}^{N_{pop}} \mathbf{p}_{best, i}(t) = \left[ \frac{1}{N_{pop}}\sum_{i=1}^{N_{pop}} p_{best, i, 1}, \dots, \frac{1}{N_{pop}}\sum_{i=1}^{N_{pop}} p_{best, i, D} \right]$$

3. **Quantum Delta-Potential Wavefunction & Position Update:**
   By solving the time-independent Schrödinger equation for a delta potential well $V(x) = -\gamma \delta(x - p)$:
   $$\psi(x) = \frac{1}{\sqrt{L}} \exp\left(-\frac{|x - p|}{L}\right)$$
   The probability distribution is $Q(x) = |\psi(x)|^2 = \frac{1}{L} \exp\left(-\frac{2|x - p|}{L}\right)$.
   Employing the Monte Carlo inverse cumulative probability transform:
   $$\mathbf{x}_{i, j}(t+1) = \mathbf{p}_{i, j}(t) \pm \beta(t) \cdot |\mathbf{mbest}_j(t) - \mathbf{x}_{i, j}(t)| \cdot \ln\left(\frac{1}{u_{i, j}}\right), \quad u_{i, j} \sim \mathcal{U}(0, 1)$$

4. **Dynamic Contraction-Expansion (CE) Scheduling:**
   $$\beta(t) = \beta_{max} - \frac{t}{T_{max}}(\beta_{max} - \beta_{min}), \quad \beta_{max} = 1.0, \, \beta_{min} = 0.5$$

5. **Pareto External Archive & Leader Selection:**
   - Non-dominated solutions are stored in an external archive $\mathcal{A}$.
   - Global leader $\mathbf{g}_{best}$ is sampled from $\mathcal{A}$ using roulette-wheel selection weighted inversely by crowding distance to promote Pareto spread.

### 5.2 Quantum-Inspired Evolutionary Algorithm (QIEA) for Discrete Allocation
For discrete vessel-to-route assignment $x_{v,r}$:
1. **Q-bit Chromosome Representation:**
   $$\mathbf{q}_k = \begin{bmatrix} \alpha_k \\ \beta_k \end{bmatrix} = \begin{bmatrix} \cos(\theta_k) \\ \sin(\theta_k) \end{bmatrix}, \quad |\alpha_k|^2 + |\beta_k|^2 = 1$$
   Where $|\beta_k|^2 = \sin^2(\theta_k)$ represents the probability that decision variable $k = 1$.

2. **Quantum Rotation Gate:**
   $$\begin{bmatrix} \cos(\theta_k(t+1)) \\ \sin(\theta_k(t+1)) \end{bmatrix} = \begin{bmatrix} \cos(\Delta \theta_k) & -\sin(\Delta \theta_k) \\ \sin(\Delta \theta_k) & \cos(\Delta \theta_k) \end{bmatrix} \begin{bmatrix} \cos(\theta_k(t)) \\ \sin(\theta_k(t)) \end{bmatrix}$$
   Where $\Delta \theta_k$ is the quantum rotation angle looked up from standard QIEA rotation tables conditioned on Pareto dominance.

---

## 6. Algorithmic Benchmarking Protocol

To strictly satisfy Deliverable 5:
- **Competing Solvers:** MO-QPSO vs. NSGA-II vs. Standard Multi-Objective PSO.
- **Controlled Evaluation Parity:** Exactly 4,000 function evaluations ($N_{pop} = 40, T_{max} = 100$).
- **Statistical Replication:** 10 runs with fixed seeds $\{101, 102, \dots, 110\}$.
- **Metrics Computed:**
  1. **Hypervolume (HV):** Volume of objective space dominated relative to nadir reference point.
  2. **Inverted Generational Distance (IGD):** Distance from reference Pareto front.
  3. **Spacing ($S$):** Standard deviation of inter-solution Euclidean distances.
  4. **Wall-clock Runtime:** Execution time in seconds.
