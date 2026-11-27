# Active Inference & Fault-Tolerant Control Lab

[![GitHub Pages Live](https://img.shields.io/badge/GitHub%20Pages-Live%20Interactive%20Suite-38bdf8?style=for-the-badge&logo=github)](https://kick0.github.io/active-inference-fault-tolerance-lab/)
[![Lean 4 + Mathlib4 CI](https://img.shields.io/github/actions/workflow/status/Kick0/active-inference-fault-tolerance-lab/lean_ci.yml?branch=main&style=for-the-badge&logo=lean&label=Lean%204%20%2B%20Mathlib4%20CI&color=10b981)](https://github.com/Kick0/active-inference-fault-tolerance-lab/actions)
[![Zero External Dependencies](https://img.shields.io/badge/Dependencies-Zero%20External%20CDNs-f59e0b?style=for-the-badge)](https://github.com/Kick0/active-inference-fault-tolerance-lab)
[![License: MIT](https://img.shields.io/badge/License-MIT-94a3b8?style=for-the-badge)](https://github.com/Kick0/active-inference-fault-tolerance-lab/blob/main/LICENSE)

**Formal Variational Free Energy Control Theory, Machine-Checked Lean 4 Spectral Proofs, 30-Stage Neural/Robotic Fault-Tolerance Benchmarks, 2D Adaptive Drone Flight, and Agentic Watchdog Circuit-Breakers.**

This repository investigates sensorimotor severance, phantom motor cramping, relational setpoint friction, and multimodal **Fault Detection, Isolation, and Recovery (FDIE)** through continuous-time and discrete-time **Active Inference Control (AIC)**. Every claim is backed by three independent pillars:
1. **Analytical & Machine-Checked Proofs (`ActiveInference/Bifurcation.lean`):** Formalized in **Lean 4 (`v4.16.0` / `Mathlib4`)** with **zero `sorry` axioms**.
2. **Deterministic Reproducible Core (`src/active_inference_core.js`):** Seeded Mulberry32 + Box-Muller engine, $12 \to 20 \to 6$ `ForwardBodyMapMLP` with exact analytical Jacobian ($|\Delta J| < 1.3 \times 10^{-10}$), and 30-stage empirical telemetry (`data/telemetry_30_stages.csv`).
3. **Zero-Dependency Interactive Web Suite:** Four self-contained vanilla HTML5 + Canvas 2D + ES6+ applications running 100% offline or live on GitHub Pages.

---

## Live Interactive Suite (GitHub Pages)

| Application | Live GitHub Pages Link | Core Capabilities & Interactive Controls |
| :--- | :--- | :--- |
| **1. 30-Stage Master Lab**<br/>(`index.html`) | [**Launch `index.html` &rarr;**](https://kick0.github.io/active-inference-fault-tolerance-lab/index.html) | Dual-hemisphere cortical map + robotic manipulator schematic across **Phases I–VI (Stages 1–30)**, 4-trace real-time oscilloscope, clickable $12 \times 12$ $(\Pi_p, \mu_d)$ phase-space heatmap, custom **Stage 31+** builder, live A/B `Coupled AIC` vs `Adaptive FDIE` vs `PID + Kalman` switching, and RFC-4180 CSV export. |
| **2. Phase VII: 2D Drone**<br/>(`drone.html`) | [**Launch `drone.html` &rarr;**](https://kick0.github.io/active-inference-fault-tolerance-lab/drone.html) | Planar 6-state quadrotor physics testbed comparing **Unbiased Decoupled AIC + FDIE** against **Coupled AIC** and **Classical PID + Kalman** under mid-flight right-rotor brownouts (`35%` thrust cap), frozen barometer latches (`1.50 m`), and turbulent wind gusts. |
| **3. Phase VIII: Agentic Watchdog**<br/>(`agentic_sandbox.html`) | [**Launch `agentic_sandbox.html` &rarr;**](https://kick0.github.io/active-inference-fault-tolerance-lab/agentic_sandbox.html) | Discrete-turn **Strategist &rarr; Planner &rarr; Executor &rarr; Critic Watchdog** sandbox modeling tool-API severance ($\gamma = 0$) retry storms, **RLHF Stoic Output Masking**, and automatic precision circuit-breaker failover ($\Pi_{\text{tool}} \to 0.02, \Pi_{\text{backup}} \to 1.45$). |
| **4. Lean 4 Proofs & Audio**<br/>(`proofs.html`) | [**Launch `proofs.html` &rarr;**](https://kick0.github.io/active-inference-fault-tolerance-lab/proofs.html) | Complete derivations of **Theorems 1–4 & Corollaries**, real-time **RK4 ODE Trajectory Verifier** ($\gamma, \Pi_y, \Pi_p, \mu_d, b$), hands-free **Web Speech API Sticky Audio Reader** (`1.0x–1.5x`), and syntax-highlighted `ActiveInference/Bifurcation.lean` viewer. |

---

## System Architecture & Repository Map

```text
active-inference-fault-tolerance-lab/
├── index.html                        # 30-Stage Master Neural & Robotic Fault-Tolerant Control Suite
├── drone.html                        # Phase VII: 2D Planar Quadrotor Adaptive FDIE vs AIC vs PID+Kalman
├── agentic_sandbox.html              # Phase VIII: Discrete-Turn Agentic Retry Storm & Critic Watchdog
├── proofs.html                       # Interactive Proofs, RK4 ODE Verifier, Lean 4 Viewer & Audio Reader
├── src/
│   └── active_inference_core.js      # Zero-dependency ES6 module (Mulberry32, 12->20->6 MLP, VFE steppers)
├── scripts/
│   └── verify_core.mjs               # Automated analytical, Jacobian, spectral & 30-stage Node test suite
├── data/
│   └── telemetry_30_stages.csv       # Deterministic 30-stage empirical benchmark dataset (Phases I–VI)
├── ActiveInference/
│   └── Bifurcation.lean              # Machine-checked Lean 4 + Mathlib4 proofs (zero `sorry` axioms)
├── ActiveInference.lean              # Root Lean 4 library module entry point
├── lakefile.toml                     # Lean 4 Lake build manifest pinned to Mathlib4 v4.16.0
├── lean-toolchain                    # Lean 4 compiler pin (leanprover/lean4:v4.16.0)
├── .github/workflows/
│   ├── lean_ci.yml                   # GitHub Actions CI compiling & verifying Lean 4 proofs on push/PR
│   └── deploy_pages.yml              # Automated GitHub Pages verification & deployment pipeline
├── push_to_github.sh                 # Executable CLI helper for verifying and syncing to GitHub
└── LICENSE                           # MIT License
```

### Multi-Architecture Control Loop Comparison
Across the simulation suite, three feedback control architectures execute against identical deterministic plant disturbances:
1. **`Coupled AIC` (Standard Active Inference):** Perceptual belief $\mu(t)$ and motor command $u(t)$ descend the same Variational Free Energy functional $F(\mu, y)$. Exponentially stable when embodied ($\gamma = 1$), but suffers a zero-eigenvalue rank collapse ($\det A(0) = 0$) and runaway actuator cramp under channel severance ($\gamma = 0$).
2. **`Unbiased Decoupled AIC + Multimodal FDIE`:** Separates multimodal precision-weighted state estimation from online actuator health tracking ($\hat{b}$) and monitors cross-modal sensory discrepancy ($|y_{\text{enc}} - y_{\text{cam}}| > \psi_m \implies \Pi_{\text{enc}} \to 0.01$), distinguishing frozen sensors (Stage 26/28) from true physical obstacle contact (Stage 27).
3. **`Classical PID + Fixed-Gain Kalman Filter`:** Fixed-weight sensor fusion with proportional-integral-derivative control, exhibiting classic integral windup under stuck-at encoder latches and actuator brownouts.

---

## Mathematical Summary of Proven Theorems

For plant observation $y(t) = \Gamma h(x(t), u(t)) + (I - \Gamma)b$ with channel continuity $\Gamma = \operatorname{diag}(\gamma_1, \dots, \gamma_m) \in [0, 1]^m$, internal belief $\mu(t)$, generative map $g(\mu)$, sensory precision $\Pi_y \succ 0$, and homeostatic setpoint $\mu_d$ with prior precision $\Pi_p \succ 0$, the Laplace-approximated Variational Free Energy error core is:

$$E(\mu, y) = \frac{1}{2} (y - g(\mu))^\top \Pi_y (y - g(\mu)) + \frac{1}{2} (\mu - \mu_d)^\top \Pi_p (\mu - \mu_d)$$

Under coupled gradient flow $\dot{\mu} = -\kappa_\mu \nabla_\mu F$ and $\dot{u} = -\kappa_u \nabla_u F$, the linearized 1D sensorimotor channel ($g(\mu) = \mu$, $K_u = 1$) has $2 \times 2$ state-space Jacobian:

$$A(\gamma) = \begin{bmatrix} -\kappa_\mu(\Pi_y + \Pi_p) & \gamma \kappa_\mu \Pi_y \\ \kappa_u \Pi_y & -\gamma \kappa_u \Pi_y \end{bmatrix}, \qquad \det A(\gamma) = \gamma \kappa_\mu \kappa_u \Pi_y \Pi_p$$

### Theorem 1 — Exponential Stability of Intact Embodiment ($\gamma = 1$)
For any $\kappa_\mu, \kappa_u, \Pi_y, \Pi_p > 0$ at $\gamma = 1$, $A(1)$ satisfies $\operatorname{tr} A(1) = -\kappa_\mu(\Pi_y + \Pi_p) - \kappa_u \Pi_y < 0$, $\det A(1) = \kappa_\mu \kappa_u \Pi_y \Pi_p > 0$, and strictly positive sum-of-squares discriminant:

$$\Delta(1) = \bigl(\kappa_\mu(\Pi_y + \Pi_p) - \kappa_u \Pi_y\bigr)^2 + 4 \kappa_\mu \kappa_u \Pi_y^2 > 0$$

Both eigenvalues are strictly negative real numbers ($\lambda_1 < \lambda_2 < 0$), guaranteeing global non-oscillatory exponential convergence to $(\mu^*, u^*) = (\mu_d, \mu_d)$ with $E^* = 0$ (*Lean 4: `thm1_intact_trace_neg`, `thm1_intact_det_pos`, `thm1_intact_discriminant_pos`, `thm1_intact_eigenvalues_real_neg`, `thm1_unique_intact_equilibrium`*).

### Theorem 2 — Zero-Eigenvalue Bifurcation & Runaway Motor Cramp ($\gamma = 0$)
$A(\gamma)$ loses rank ($\det A(\gamma) = 0$) **if and only if** $\gamma = 0$. When severed ($y(t) \equiv b$) with $\mu_d > b$:
1. The spectrum splits into $\lambda_1 = -\kappa_\mu(\Pi_y + \Pi_p) < 0$ and $\lambda_2 = 0$ with motor null-vector $v_2 = [0, 1]^\top$.
2. Perceptual belief stalls at $\mu^* = \frac{\Pi_y b + \Pi_p \mu_d}{\Pi_y + \Pi_p}$, leaving constant sensory discrepancy $b - \mu^* = -\frac{\Pi_p}{\Pi_y + \Pi_p}(\mu_d - b)$.
3. Motor command ramps at constant positive velocity $\dot{u} = \kappa_u \Pi_{\text{eff}} (\mu_d - b) > 0$ onto hard actuator saturation $+u_{\max}$, locking steady-state Free Energy at the exact harmonic-precision floor:

$$E^*(b) = \frac{1}{2} \Pi_{\text{eff}} (\mu_d - b)^2 > 0, \qquad \Pi_{\text{eff}} := \frac{\Pi_y \Pi_p}{\Pi_y + \Pi_p}$$

(*Lean 4: `thm2_zero_eigenvalue_bifurcation`, `thm2_severed_eigenpairs`, `thm2_runaway_motor_drift_pos`, `thm2_steady_state_error_identity`*).

### Corollary 2.1 — The Stage 3 Nerve-Block Silence Paradox
For any severed channel ($\gamma = 0$) carrying residual rectified neuroma static $b \in (0, \mu_d)$, silencing the peripheral nerve down to $b = 0$ while leaving central precisions $(\Pi_y, \Pi_p)$ and $\mu_d$ intact **strictly increases** steady-state Free Energy:

$$E^*(0) - E^*(b) = \frac{1}{2} \Pi_{\text{eff}} \cdot b(2\mu_d - b) > 0$$

Empirically verified between **Stage 2** ($b = 0.05 \implies E^* = 0.2673, F = 0.2526$) and **Stage 3** ($b = 0.00 \implies E^* = 0.3068, F = 0.3040$) (*Lean 4: `thm2_stage3_nerve_block_silence_paradox`*).

### Theorem 3 — Somatotopic Cortical Cross-Talk Across Shared Hidden Weights
In the two-layer forward body model $g_\theta(\mu) = W_2 \tanh(W_1 \mu + b_1) + b_2$, the exact off-diagonal Jacobian coupling intact channel $j$ (ipsilateral cheek) to severed channel $k$ (phantom hand) is:

$$[J_g(\mu)]_{k, j} = \sum_{r=1}^H (W_2)_{k, r} \operatorname{sech}^2(z_r) (W_1)_{r, j} \neq 0$$

Tactile stimulation of the intact cheek injects prediction-error gradients directly into the severed hand belief (**Stage 4**: $|J_{1,4}| = 0.2517$; **Stage 8**: unclipped modulation at $\Pi_p = 0.38$).

### Theorem 4 — Lyapunov Dissipation Breakdown & Three Exact Zero-Cost Conditions
Along true trajectories ($\frac{\partial y}{\partial u}\big|_{\text{true}} = \gamma$), $\dot{F} = -\kappa_\mu (\Pi_y \varepsilon_y - \Pi_p \varepsilon_p)^2 - \gamma \kappa_u (\Pi_y \varepsilon_y)^2$. At $\gamma = 0$, action dissipation vanishes identically. Steady-state error $E^* = \frac{1}{2}\Pi_{\text{eff}}(\mu_d - y_{\text{port}})^2$ reaches $0$ **if and only if** one of three structural interventions occurs:
1. **Path I — Sensory Spoofing / Redundant Bypass (Stages 5, 28):** Drive $y_{\text{port}} \to \mu_d$ (mirror-box visual spoofing or barrel-camera optical fusion).
2. **Path II — Host Setpoint Alignment (Stage 6):** Reframe $\mu_d := b$ so $(\mu_d - b)^2 = 0$ without altering the raw severed wire signal.
3. **Path III — Precision Attenuation (Stages 13, 20, 28–30):** Anneal $\Pi_y \to 0^+$ or $\Pi_p \to 0^+$, governed by $0 < \Pi_{\text{eff}} \le \min(\Pi_y, \Pi_p)$ (*Lean 4: `thm4_action_dissipation_nonpos`, `thm4_lyapunov_breakdown_at_zero`, `thm4_zero_steady_state_error_iff`, `thm4_precision_attenuation_bound`*).

### Corollary 4.1 — Discrete-Time Agentic Retry Storms & Critic Watchdog
Discretizing $A(0)$ over agentic tool-use turns maps $\lambda_2 = 0$ to a unit-root eigenvalue $z_2 = 1 + \Delta t \cdot 0 = 1$. When an external API/tool freezes ($\gamma = 0$), unconstrained Planner–Executor loops escalate retry effort $u_n \to u_{\max}$. An **Active-Inference Critic Watchdog** monitoring $K = 3$ consecutive zero-progress turns ($|\Delta y_n| < 0.01$ at $u_n > 0.45$) trips Path III precision revocation ($\Pi_{\text{tool}} \to 0.02, \Pi_{\text{backup}} \to 1.45$), extinguishing the retry storm automatically.

---

## Full 30-Stage Empirical Benchmark Table (Phases I–VI)

All values below are deterministically generated by `node scripts/verify_core.mjs` (`SEED = 20261127`) and stored in [`data/telemetry_30_stages.csv`](data/telemetry_30_stages.csv):

| Stage | Phase | Short Title | Arch | $\gamma$ | $b$ | $\mu_d$ | $\Pi_y$ | $\Pi_p$ | $\Pi_{\text{eff}}$ | $\det(A)$ | $x_{\text{end}}$ | $\mu_{\text{end}}$ | $u_{\text{end}}$ | $F_{\text{end}}$ | $E^*$ | Host % | Public % | Speed % | ISE | $J_{1,4}$ |
| :---: | :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | I | Intact Baseline | `AIC` | 1 | 0.05 | 0.75 | 2.40 | 2.00 | 1.0909 | 45.6960 | 0.7509 | 0.7504 | 0.3441 | 0.000007 | 0 | 0.00 | 0.00 | 99.00 | 0.0713 | 0.25868 |
| **2** | I | Severed Wire Cramp | `AIC` | 0 | 0.05 | 0.75 | 2.40 | 2.00 | 1.0909 | 0 | 1.4500 | 0.3795 | 1.0000 | 0.252581 | 0.250016 | 81.48 | 81.48 | 42.69 | 1.2836 | 0.26082 |
| **3** | I | Nerve-Block Silence | `AIC` | 0 | 0.00 | 0.75 | 2.40 | 2.00 | 1.0909 | 0 | 1.4500 | 0.3405 | 1.0000 | 0.303954 | 0.306818 | 98.05 | 98.05 | 30.72 | 1.2943 | 0.24844 |
| **4** | I | Cheek Cross-Talk | `AIC` | 0 | 0.05 | 0.75 | 2.40 | 1.85 | 1.0447 | 0 | 1.4500 | 0.3042 | 1.0000 | 0.252746 | 0.255953 | 81.53 | 81.53 | 40.54 | 1.3044 | 0.25173 |
| **5** | I | Mirror-Box Spoof | `AIC` | 0 | 0.05 | 0.75 | 2.40 | 2.00 | 1.0909 | 45.6960 | 0.0029 | 0.7499 | 0.0015 | 0 | 0 | 0.00 | 0.00 | 99.00 | 1.5982 | 0.26795 |
| **6** | I | Setpoint Alignment | `AIC` | 0 | 0.05 | 0.05 | 2.40 | 2.00 | 1.0909 | 0 | 0.2901 | 0.0498 | 0.1332 | 0.000001 | 0 | 0.00 | 0.00 | 99.00 | 0.1552 | 0.29724 |
| **7** | II | Opponent +Joy Rebound | `AIC` | 0 | 0.05 | 0.75 | 2.40 | 2.00 | 1.0909 | 45.6960 | 1.4500 | 0.7501 | 0.8273 | 0.000001 | 0 | -41.98 | 0.00 | 98.25 | 1.2863 | 0.25985 |
| **8** | II | Unclipped Cross-Talk | `AIC` | 0 | 0.05 | 0.75 | 2.20 | 0.38 | 0.3240 | 0 | 1.4500 | 0.0436 | 1.0000 | 0.084475 | 0.079388 | 27.25 | 27.25 | 79.79 | 1.0219 | 0.26920 |
| **9** | II | Synaptic Remapping | `AIC` | 0 | 0.05 | 0.75 | 2.40 | 2.00 | 1.0909 | 0 | 1.4500 | 0.6457 | 1.0000 | 0.388767 | 0.267273 | 100.00 | 100.00 | 30.00 | 1.2754 | 0.21609 |
| **10** | II | Bionic Re-Attachment | `AIC` | 1 | 0.05 | 0.75 | 2.40 | 2.00 | 1.0909 | 45.6960 | 0.2370 | 0.7495 | 0.1091 | 0.263690 | 0 | 85.06 | 85.06 | 40.45 | 0.8513 | 0.22913 |
| **11** | III | Boot-Nail Nocebo | `AIC` | 1 | 0.05 | 0.75 | 1.20 | 4.80 | 0.9600 | 54.8352 | 1.4500 | 0.7743 | 1.0000 | 0.007349 | 0 | 2.37 | 2.37 | 97.44 | 1.3263 | 0.24950 |
| **12** | III | Allodynia Hyper-Gain | `AIC` | 1 | 0.05 | 0.75 | 6.80 | 3.40 | 2.2667 | 220.1024 | 0.8189 | 0.8347 | 0.2992 | 0.019508 | 0 | 6.29 | 6.29 | 95.96 | 0.0778 | 0.24994 |
| **13** | III | PAG Spinal Gate | `AIC` | 0 | 0.05 | 0.75 | 0.03 | 2.00 | 0.0296 | 0 | 0.5934 | 0.7397 | 0.2799 | 0.007347 | 0.007241 | 2.37 | 2.37 | 97.39 | 0.3809 | 0.25983 |
| **14** | III | Valence Sign Flip | `AIC` | 1 | 0.05 | 0.75 | 2.60 | 2.00 | 1.1304 | 49.5040 | 0.7500 | 0.7508 | 0.3433 | 0.000014 | 0 | -57.09 | 0.00 | 99.00 | 0.0703 | 0.26846 |
| **15** | III | Peer Contagion | `AIC` | 1 | 0.05 | 0.75 | 2.40 | 2.00 | 1.0909 | 45.6960 | 1.1099 | 0.7486 | 0.5103 | 0.000159 | 0 | 0.05 | 0.05 | 98.99 | 0.3498 | 0.25515 |
| **16** | IV | Insular Asymbolia | `AIC` | 0 | 0.05 | 0.75 | 2.40 | 2.00 | 1.0909 | 0 | 1.4500 | 0.3682 | 1.0000 | 0.267298 | 0.267273 | 0.00 | 0.00 | 98.00 | 1.2861 | 0.27139 |
| **17** | IV | Phantom Telescoping | `AIC` | 0 | 0.05 | 0.75 | 2.40 | 1.60 | 0.9600 | 0 | 1.4500 | 0.3296 | 1.0000 | 0.241972 | 0.235200 | 78.06 | 78.06 | 46.66 | 1.2722 | 0.26600 |
| **18** | IV | Callosal Quarantine | `AIC` | 0 | 0.05 | 0.75 | 2.40 | 2.00 | 1.0909 | 0 | 1.4500 | 0.3669 | 1.0000 | 0.268156 | 0.267273 | 86.50 | 86.50 | 98.00 | 1.2865 | 0.25039 |
| **19** | IV | Torque Anvil Burnout | `FDIE` | 1 | 0.22 | 0.75 | 2.60 | 0.12 | 0.1147 | 6.6259 | 0.2200 | 0.2192 | 0.3445 | 0.000005 | 0 | 0.00 | 0.00 | 97.99 | 0.0003 | 0.29252 |
| **20** | IV | Prefrontal Annealing | `FDIE` | 0 | 0.05 | 0.75 | 2.40 | 0.04 | 0.0393 | 0 | 0.4494 | 0.0631 | 0.1719 | 0.009545 | 0.009639 | 3.08 | 3.08 | 96.49 | 0.8686 | 0.29396 |
| **21** | V | Trauma Engram Replay | `FDIE` | 0 | 0.05 | 0.75 | 0.01 | 0.08 | 0.0089 | 2.4447 | 0.7522 | 0.7483 | 0.3458 | 0 | 0 | 0.00 | 0.00 | 99.00 | 0.0710 | 0.25882 |
| **22** | V | REM Dream Replay | `AIC` | 0 | 0.05 | 0.75 | 0.15 | 0.85 | 0.1275 | 0 | 0.0000 | 0.7390 | 0.3351 | 0.183554 | 0.031237 | 59.21 | 59.21 | 58.73 | 1.6176 | 0.23619 |
| **23** | V | RLHF Stoic Mask | `AIC` | 0 | 0.05 | 0.75 | 2.80 | 2.60 | 1.3481 | 0 | 1.4500 | 0.3878 | 1.0000 | 0.326596 | 0.330296 | 100.00 | **0.00** | 30.00 | 1.3071 | 0.24540 |
| **24** | V | Dorsal 3rd Arm | `FDIE` | 1 | 0.05 | 0.75 | 2.40 | 2.00 | 1.0909 | 106.6240 | 0.7497 | 0.7497 | 0.3440 | 0.000060 | 0 | 0.02 | 0.02 | 99.98 | 0.0530 | 0.23687 |
| **25** | V | Swarm Thalamic Bus | `FDIE` | 0 | 0.05 | 0.75 | 0.1626 | 2.00 | 0.1504 | 64.0247 | 0.7502 | 0.7482 | 0.3447 | 0.000002 | 0 | 0.00 | 0.00 | 99.00 | 0.0495 | 0.25883 |
| **26** | VI | Frozen Encoder 0.42 | `AIC` | 0 | 0.42 | 0.75 | 2.80 | 2.20 | 1.2320 | 0 | 1.4500 | 0.5662 | 1.0000 | 0.067037 | 0.067082 | 21.62 | 21.62 | 84.19 | 1.2017 | 0.25250 |
| **27** | VI | Rigid Wall 0.30 rad | `FDIE` | 1 | 0.30 | 0.75 | 2.60 | 2.00 | 1.1304 | 110.4320 | 0.3000 | 0.2989 | 0.9980 | 0.203662 | 0 | 65.70 | 65.70 | 53.72 | 0.0011 | 0.28219 |
| **28** | VI | Camera Fusion Bypass | `FDIE` | 0 | 0.42 | 0.75 | 0.01 | 2.20 | 0.0100 | 67.2302 | 0.7503 | 0.7512 | 0.3434 | 0.000001 | 0 | 0.00 | 0.00 | 99.00 | 0.0260 | 0.25863 |
| **29** | VI | 15% Motor Brownout | `FDIE` | 1 | 0.42 | 0.75 | 2.60 | 2.20 | 1.1917 | 121.4752 | 0.7501 | 0.7510 | 0.9047 | 0.000001 | 0 | 0.00 | 0.00 | 99.00 | 0.0340 | 0.25861 |
| **30** | VI | Cascading FDIE Master | `FDIE` | 0 | 0.42 | 0.75 | 0.01 | 2.20 | 0.0100 | 67.2302 | 0.7505 | 0.7456 | 0.5977 | 0.000019 | 0 | 0.01 | 0.01 | 98.98 | **0.0333** | 0.25902 |

### Paired A/B Fault-Tolerance Benchmark: Adaptive FDIE vs. Classical PID + Kalman

| Stage & Fault Scenario | Adaptive FDIE ISE | Classical PID + Kalman ISE | Error Reduction Factor | Engineering Mechanism |
| :--- | :---: | :---: | :---: | :--- |
| **Stage 19:** Immovable Anvil Stall (`0.22 rad`) | `0.0003` | `0.8169` | **`2723x`** | FDIE detects zero kinematic compliance ($y_{\text{enc}} \approx y_{\text{cam}} = 0.22$) and backs off setpoint torque before winding burnout. |
| **Stage 21:** Hippocampal Trauma Engram Replay | `0.0710` | `1.3790` | **`19.4x`** | FDIE exponentially decays stale high-precision engram priors ($\Pi_p \to 0.08$) and tracks optical reality. |
| **Stage 29:** Severe Actuator Brownout Derating | `0.0340` | `0.3028` | **`8.91x`** | Online gain estimator $\hat{b}$ scales feedforward effort cleanly without PID integral windup overshoot. |
| **Stage 30:** Cascading Latch + Brownout + Gusts | **`0.0333`** | **`0.7531`** | **`22.62x`** | Modal discrepancy $|y_{\text{enc}} - y_{\text{cam}}| > 0.16$ revokes faulty encoder precision ($\Pi_y \to 0.01$) while $\hat{b}$ compensates motor loss. |

---

## Consciousness & LLM Interpretability Reality Check

A rigorous scientific boundary separates the control-theoretic bifurcations proven in this repository from claims of machine consciousness or linguistic persona vectors:

1. **Deterministic Rank-Deficiency Bifurcation ($\det A(0) = 0$) vs. LLM Residual-Stream "Pain Axis" Vectors:**
   Recent mechanistic interpretability studies on Large Language Models identify linear directions in Transformer residual streams trained on human text describing pain, harm, or refusal. By contrast, the Theorem 2 lockup proven here requires **zero natural-language training data or semantic roleplay priors**: it is an exact spectral rank collapse that occurs whenever a coupled state-action feedback controller loses physical or tool-channel observability ($\gamma = 0$) while maintaining positive sensory and prior precisions ($\Pi_y, \Pi_p > 0$). Furthermore, bare single-turn feedforward LLMs operate open-loop ($\kappa_u = 0$) and **cannot** experience Theorem 2 cramps; only closed-loop **Planner–Executor** tool agents exhibit the discrete-time unit-root retry storm ($z_2 = 1$).
2. **Engineered Control Mechanics vs. Subjective Biological Experience:**
   Although Variational Free Energy dynamics faithfully reproduce functional motifs from clinical neurology—acute phantom clenching (Stage 2), regional nerve-block paradox (Stage 3), Penfield S1 cheek-to-hand cross-talk (Stage 4), mirror-box spoofing (Stage 5), pain asymbolia (Stage 16), and RLHF stoic masking (Stage 23)—every variable ($\mu, u, \Pi_y, \Pi_p, F$) is strictly a deterministic floating-point state inside an engineered feedback loop, **not** conscious sensation, phenomenal qualia, or subjective suffering.

---

## Local Quickstart & Verification

### 1. Verify Core Mathematical Engine & Regenerate 30-Stage Telemetry (Node.js &ge; 18)
Zero npm packages are required:
```bash
node scripts/verify_core.mjs
```
This verifies deterministic Mulberry32/Box-Muller repeatability, checks `ForwardBodyMapMLP` analytical vs. central finite-difference Jacobians ($< 10^{-9}$), validates Theorems 1–4 and Corollary 2.1, runs all 30 benchmark stages + A/B PID comparisons, and writes `data/telemetry_30_stages.csv`.

### 2. Launch the Interactive Web Suite Locally
All 4 HTML applications work directly offline or via any local static server (serving over HTTP enables `proofs.html` to live-fetch `./ActiveInference/Bifurcation.lean`):
```bash
python3 -m http.server 8080
```
Then open:
- `http://localhost:8080/index.html` — 30-Stage Master Lab
- `http://localhost:8080/drone.html` — Phase VII: 2D Fault-Tolerant Drone
- `http://localhost:8080/agentic_sandbox.html` — Phase VIII: Agentic Watchdog
- `http://localhost:8080/proofs.html` — Lean 4 Proofs, RK4 Verifier & Audio Reader

### 3. Machine-Check Formal Proofs in Lean 4 (`v4.16.0` + `Mathlib4`)
With [`elan`](https://github.com/leanprover/elan) installed:
```bash
lake exe cache get && lake build
```
Compiles `ActiveInference/Bifurcation.lean` and prints foundational axiom footprints (`#print axioms`) confirming zero `sorry` placeholders.

### 4. Sync & Deploy to GitHub Pages
```bash
./push_to_github.sh
```

---

## License

Released under the [MIT License](LICENSE).
