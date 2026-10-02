# Agent B: Prediction and Evaluation Research Report
**Project:** SIH26138 — Quantum-Inspired Fuel Consumption Prediction and Green Fleet Optimization  
**Role:** Prediction and Evaluation Researcher  
**Date:** 2026-10-03  
**Status:** Complete — Decision Ready

---

## 1. Executive Summary

This report establishes a scientifically defensible machine learning pipeline for ship fuel consumption prediction, directly addressing **Deliverable 1** of the SIH26138 specification:
> *"Quantum-inspired predictive model for vessel fuel consumption: Input features (speed, load, weather, vessel type), Prediction accuracy and statistical models."*

### Key Findings & Limitations
1. **The 3-Vessel Generalization Bottleneck:** FuelCast contains only three ships (*Poseidon*, *Triton*, *Ceto*). A purely empirical model trained on these three ships **cannot statistically generalize** to unseen merchant ship archetypes (such as Capesize bulk carriers or 20,000 TEU container ships) without hybrid physics-informed grounding.
2. **Defensible Modeling Strategy:** We adopt a **Physics-Informed Hybrid Architecture**:
   - An underlying hydrodynamic baseline derived from the **Admiralty Coefficient** and naval resistance equations ($P \propto \Delta^{2/3} V^3 + \Delta R_{weather}$).
   - A **Quantum-Inspired Machine Learning (QIML)** residual compensator (Quantum Kernel Ridge Regression / Quantum-Inspired Feature Map) benchmarked rigorously against classical Ridge Regression, Random Forest, and LightGBM/XGBoost.
3. **Rigorous Validation Protocol:** No random $k$-fold cross-validation (which violates temporal ordering and causes extreme optimistic bias). Validation must strictly enforce **chronological forward splits** and **leave-one-vessel-out cross-validation (LOVO-CV)**.

---

## 2. Unit Conversions & Physical Formulations

In shipping and naval architecture, fuel consumption is expressed in different units across operational levels:
- **Mass Flow Rate ($\dot{m}_{f}$):** Standard SI unit is kilograms per second ($\text{kg/s}$).
- **Daily Fuel Consumption ($F_{day}$):** Standard operational unit is metric tonnes per day ($\text{t/day}$).
- **Specific Fuel Oil Consumption ($SFOC$):** Engine thermodynamic efficiency in grams of fuel per kilowatt-hour ($\text{g/kWh}$).

### Exact Mathematical Conversions
1. Tonnes per day to kg/s:
   $$\dot{m}_{f} \, [\text{kg/s}] = \frac{F_{day} \, [\text{t/day}] \times 1000 \, \text{kg/t}}{86400 \, \text{s/day}} = \frac{F_{day}}{86.4} \approx 0.01157407 \times F_{day}$$
2. Voyage Total Fuel Integration:
   $$F_{total} \, [\text{t}] = \int_{0}^{T} \dot{m}_{f}(t) \, dt \times \frac{1}{1000} \approx \sum_{k=1}^{N} \dot{m}_{f, k} \cdot \Delta t_{k} \times 10^{-3}$$
   For piecewise constant speed segments over distance $D$ (nautical miles) at speed $V$ (knots):
   $$\Delta t = \frac{D}{V} \, [\text{hours}] = \frac{D \times 3600}{V} \, [\text{seconds}]$$
   $$F_{segment} \, [\text{t}] = F_{day}(V, \text{weather}, \text{load}) \times \left( \frac{D}{24 \cdot V} \right)$$

---

## 3. Hydrodynamic Baseline Formulation (The Admiralty Physics Anchor)

To prevent unphysical predictions (e.g., negative fuel consumption or consumption dropping at high speeds), the model uses the classical naval propulsion baseline:

$$P_{base} = \frac{\Delta^{2/3} \cdot V^3}{C_{adm}}$$

Where:
- $\Delta$: Vessel displacement (metric tonnes), proportional to draft: $\Delta \approx \rho_{sw} \cdot L_{pp} \cdot B \cdot T_{draft} \cdot C_b$.
- $V$: Speed through water / speed over ground (knots).
- $C_{adm}$: Empirical Admiralty Coefficient (typically $400 - 650$ depending on hull form).

### Weather Added Resistance
Adverse environmental conditions induce added resistance:
$$R_{total} = R_{still\_water}(V, \Delta) + \Delta R_{wind}(V_w, \theta_{rel}) + \Delta R_{wave}(H_s, T_p, \theta_{wave})$$

- **Wind Resistance:** $\Delta R_{wind} = \frac{1}{2} \rho_{air} A_{trans} C_{wind}(\theta_{rel}) V_{rel}^2$
- **Wave Resistance (Kwon / empirical formula):** Quadratic in significant wave height $H_s$, modulated by wave direction relative to ship heading:
  $$\Delta P_{wave} \approx k_{wave} \cdot H_s^2 \cdot \cos(\theta_{rel\_wave})$$

The baseline fuel prediction is:
$$F_{base} \, [\text{t/day}] = \frac{P_{base}(V, \Delta) + \Delta P_{weather}}{1000} \times SFOC_{nominal} \times 24 \times 10^{-3}$$

---

## 4. Quantum-Inspired Prediction Models

The SIH26138 specification requires a **"Quantum-inspired predictive model for vessel fuel consumption"**.

### 4.1 What Is Genuine vs. Superficial
- **Superficial (Reject):** Calling a standard Scikit-learn MLP a "Quantum Neural Network" without mathematical basis.
- **Genuine Quantum-Inspired Models (Adopt):**
  1. **Quantum Kernel Ridge Regression (Q-KRR) / Classical Simulation of Parameterized Quantum Feature Maps:** 
     Maps classical feature vector $\mathbf{x} \in \mathbb{R}^d$ into a quantum Hilbert space $\mathcal{H}$ of dimension $2^n$ via a unitary encoding operator $U(\mathbf{x})$.
     $$k(\mathbf{x}, \mathbf{x}') = |\langle 0^{\otimes n} | U^\dagger(\mathbf{x}) U(\mathbf{x}') | 0^{\otimes n} \rangle|^2$$
     We simulate this classically using a **Chebyshev Quantum Feature Map** or an **entangling ZZ-feature map** matrix product on classical CPU.
  2. **Quantum-Inspired Random Vector Functional Link (QIRVFL) / Q-Tensor Network:**
     A non-linear projection using quantum-inspired unitary rotations and non-linear phase collapse, followed by an analytical regularized Moore-Penrose pseudoinverse or Ridge solver for weights.
  3. **Multi-scale Quantum Harmonic Oscillator Potential (QHO-Regressor):**
     Models the non-linear speed-consumption curve using Hermite-Gaussian quantum wavefunctions $\psi_n(x)$ as orthogonal basis functions.

### 4.2 Feature Engineering & Leakage-Safe Matrix
The input feature vector $\mathbf{x}_i \in \mathbb{R}^8$ at timestamp $t$:
1. $x_1$: Normalized Speed Over Ground $V_{sog} / V_{max}$ ($[0, 1]$).
2. $x_2$: Normalized Draft / Load factor $\Delta / \Delta_{max}$ ($[0, 1]$).
3. $x_3$: Significant wave height $H_s$ ($0 - 10$ m).
4. $x_4$: Relative wave direction $\cos(\theta_{wave} - \theta_{heading})$.
5. $x_5$: Relative wave direction $\sin(\theta_{wave} - \theta_{heading})$.
6. $x_6$: Relative wind speed $V_{rel\_wind}$ (knots).
7. $x_7$: Relative wind angle $\cos(\theta_{wind} - \theta_{heading})$.
8. $x_8$: One-hot encoded / continuous embedding of vessel type (Cruise Large, Cruise Small, OSV, or generic Cargo).

**Forbidden Features (Leakage Risks):**
- $\times$ Sea hours in period.
- $\times$ Sailing distance in period.
- $\times$ Cumulative flow meter reading $M(t) - M(t-1)$.
- $\times$ Total $\text{CO}_2$ or emissions.

---

## 5. Candidate Model Benchmarking Suite

To fulfill the explicit requirement: *"Benchmark the proposed quantum-inspired approach against conventional prediction methods in terms of accuracy, convergence speed, solution quality, and scalability"*, the suite must evaluate:

1. **Model 0 (Zero Baseline):** Mean predictor $\bar{y}$.
2. **Model 1 (Physics Baseline):** Pure Admiralty Cubic Resistance ($F = a \cdot V^3 + b$).
3. **Model 2 (Linear/Polynomial):** Ridge Regression with degree-3 polynomial speed terms.
4. **Model 3 (Classical Tree Ensembles):** 
   - Random Forest Regressor.
   - LightGBM / XGBoost Regressor (tuned with early stopping).
5. **Model 4 (Classical Deep Learning):** Multilayer Perceptron (MLP with residual connections).
6. **Model 5 (Quantum-Inspired Q-KRR):** Quantum Kernel Ridge Regression with ZZ-entangling feature map.
7. **Model 6 (Hybrid Physics-QIML):** Admiralty physical base + Q-KRR residual:
   $$\hat{y}(\mathbf{x}) = F_{base}(\mathbf{x}) + f_{QIML}(\mathbf{x})$$

---

## 6. Evaluation Protocol & Metrics

### 6.1 Validation Strategy
* **Chronological Time-Series Split:**
  - Train split: Oldest $70\%$ of time sequence.
  - Validation split: Subsequent $15\%$ of time sequence (for hyperparameter tuning).
  - Out-of-Time Test split: Most recent $15\%$ of time sequence (held out until final evaluation).
* **Leave-One-Vessel-Out Cross-Validation (LOVO-CV):**
  - Train on *Poseidon* + *Triton*; evaluate on *Ceto*.
  - Train on *Poseidon* + *Ceto*; evaluate on *Triton*.
  - Demonstrates empirical transferability across hull forms and exposes generalization boundaries honestly.

### 6.2 Evaluation Metrics
1. **Root Mean Squared Error (RMSE):**
   $$\text{RMSE} = \sqrt{\frac{1}{N} \sum_{i=1}^N (y_i - \hat{y}_i)^2} \quad [\text{t/day}]$$
2. **Mean Absolute Error (MAE):**
   $$\text{MAE} = \frac{1}{N} \sum_{i=1}^N |y_i - \hat{y}_i| \quad [\text{t/day}]$$
3. **Mean Absolute Percentage Error (MAPE):**
   $$\text{MAPE} = \frac{100\%}{N} \sum_{i=1}^N \left| \frac{y_i - \hat{y}_i}{y_i} \right| \quad [\%]$$
4. **Coefficient of Determination ($R^2$):**
   $$R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}$$
5. **Computational Latency:** Inference time per waypoint in milliseconds ($\text{ms/query}$).

---

## 7. Researcher Directive to Orchestrator
1. **Never fabricate benchmark scores:** In Phase 0, all experimental results must be clearly labeled as **"PENDING EMPIRICAL RUN"** until the scripts have executed on the actual data.
2. **Hybrid Physics-ML is mandatory:** Do not rely on pure neural or quantum-inspired models without physics constraints; pure data-driven models predict unphysical trends when extrapolating beyond FuelCast's speed range ($10 - 22$ knots).
3. **Generalization disclaimer:** Clearly state to hackathon judges that FuelCast encompasses passenger and offshore support vessels. Commercial fleet extensions for container/bulk carriers use calibrated empirical coefficients from EU MRV and IMO GHG Studies.
