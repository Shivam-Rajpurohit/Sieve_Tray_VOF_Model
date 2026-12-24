## 1. Process Simulation (DWSIM)

Before moving to 3D multiphase CFD, a steady-state process simulation of the binary **Ethanol–Water** distillation column was built in **DWSIM** to establish the thermodynamic baseline and extract realistic boundary conditions for the tray under study.

- **Simulation File:** [`Column_1.dwxmz`](files/Column_1.dwxmz)
- **Property Package:** NRTL
- **Operating Conditions:** Pressure = 101.325 kPa | Reflux Ratio = 2 | Feed = 35 kmol/h (50 mol% Ethanol)

![DWSIM Flowsheet](assets/DWSim_simulation.png)

### Key Stream Conditions Extracted for CFD (Tray 8)

| Parameter | Vapor Entering Tray | Liquid Entering Tray |
| :--- | :---: | :---: |
| Mass Flow Rate (kg/s) | 4.048 | 2.574 |
| Temperature (K / °C) | 351.96 K (78.81 °C) | 351.96 K (78.81 °C) |
| Density ($\text{kg/m}^3$) | 1.343 | 762.57 |
| Viscosity ($\text{Pa}\cdot\text{s}$) | $1.121 \times 10^{-5}$ | $4.097 \times 10^{-4}$ |
| Composition (Ethanol mol frac.) | 0.7400 | 0.6828 |
| Surface Tension (N/m) | — | 0.031855 |

## 2. Hand Calculations & Geometric Scaling

With baseline stream properties extracted from DWSIM, a scaled-down sieve tray was designed for CFD modeling. Full-scale industrial sieve trays exceed 1 m in diameter while containing hundreds of millimeter-scale orifices (2–10 mm)—resolving that geometry directly in Ansys Fluent would require millions of cells, far beyond the compute budget of a mid-range laptop. To keep the mesh within **70,000–80,000 cells** while preserving key geometric ratios, the tray area and volumetric flow rates were scaled down systematically.

- **Flow & Velocity Basis:** Volumetric flow rates were computed from the DWSIM mass flows and densities. Using standard **10% downcomer area** sizing, inlet vapor and liquid velocities were derived to maintain representative operating conditions.
- **Orifice & Deck Geometry:** A standard hole diameter of **2 mm** and plate thickness of **1 mm** were selected. A **40 mm** tray width/diameter was chosen to cleanly arrange **32 sieve holes** across the deck while maintaining a fractional hole area ($\phi = A_h / A_a$) of **0.10**.
- **Weir & Froth Height:** The aeration factor ($\beta$) was calculated and a weir height ($h_w$) of **10 mm** was selected. Liquid crest height over the weir ($h_{ow}$) was estimated using the **Francis Weir formula** for the DWSIM liquid load.
- **Tray Spacing:** A tray spacing of **70 mm** was selected for the scaled domain to capture vapor disengagement and recirculation while capping the total mesh count at **70k–80k cells**.

*(Full calculation sheet: [`hand_calcs.md`](files/hand_calcs.md) — see comparison table in Section 3 for theoretical vs. CFD pressure drop.)*

## 3. Ansys Fluent Simulation

With the scaled parameters finalized, the 40 mm sieve tray geometry was modeled in **Ansys Discovery** with **70 mm of freeboard** above the tray deck to capture phase interaction and vapor disengagement.

### 3.1 Meshing & Solver Setup
- **Mesh Type:** Poly-hexcore (chosen to resolve orifice geometry while keeping cell count manageable for transient runs)
- **Mesh Sizing:** Min cell size = `0.33 mm` | Max cell size = `2.64 mm` | Growth rate = `1.3`
- **Mesh Quality:** `70,501` total cells | Min Orthogonal Quality = `0.20` | Max Skewness = `0.54`
- **Multiphase & Turbulence Models:** 2-phase **Volume of Fluid (VOF)** with **$k$-$\omega$** turbulence; fluid properties imported from DWSIM (Tray 8)
- **Initialization:** Tray deck and inlet downcomer patched to **26 mm** liquid height to bypass slow liquid arrival caused by small transient time steps
- **Mesh File:** [`FinalTrayModel.dsco`](files/FinalTrayModel.dsco)

### 3.2 Simulation Runs
Three transient simulations were performed to evaluate inlet velocity and VOF formulation:

| Run | Vapor Inlet ($v_a$) | VOF Formulation | Courant Limit | Interface Scheme | Observed Behavior |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Run 1** | `1.00 m/s` | Implicit VOF | Fixed `Co = 2.0` | Implicit | High vapor momentum lifted liquid off the tray deck; unstable froth bed |
| **Run 2** | `0.33 m/s` | Implicit VOF | Fixed `Co = 2.0` | Implicit | Liquid remained near deck, but bubble/liquid interfaces were smeared/diffusive |
| **Run 3 (Final)** | `0.33 m/s` | **Explicit VOF** | Max `Co = 0.5` | **`Geo-Reconstruct`** | Sharp discrete froth formation and stable transient mixing |

#### Run 1 — Implicit VOF (`1.00 m/s`)
![Run 1 Implicit VOF - 1.00 m/s](assets/implicit1ms.gif)
*Vapor phase pathlines rising through the tray deck. At `1.00 m/s`, the high vapor momentum blows and lifts the liquid bulk upward into the freeboard instead of sustaining a stable froth bed.*

#### Run 2 — Implicit VOF (`0.33 m/s`)
![Run 2 Implicit VOF - 0.33 m/s](assets/phase_implicit_slow.png)
*Phase distribution at reduced velocity (`0.33 m/s`). Liquid remains on the tray deck, but the Implicit VOF formulation noticeably smears the gas–liquid interface, artificially lowering capillary resistance.*

#### Run 3 — Explicit VOF (`0.33 m/s`, Final Part 1)
![Run 3 Explicit VOF - 0.33 m/s](assets/explicit0.33ms.gif)
*Transient mixing with Explicit VOF (`Geo-Reconstruct`, `Co ≤ 0.5`). Sharp interface tracking resolves discrete vapor cavities and dynamic bubbling pulses across the orifices.*

| Cross-Section 1 | Cross-Section 2 | Bubble Formation |
| :---: | :---: | :---: |
| ![Tray Cross-Section 1](assets/cross_section_tray_1.png) | ![Tray Cross-Section 2](assets/cross_section_tray_2.png) | ![Bubble Formation](assets/bubbles.png) |

*Cross-sections parallel to the downcomers showing vapor coalescence and liquid lifting above the deck, alongside orifice-level bubble generation across the equilateral hole layout (red = vapor, blue = liquid).*

### 3.3 Pressure Drop Validation (`26 mm` Patched Height)
Area-weighted static pressure drop ($\Delta P = P_{\text{in}} - P_{\text{out}}$) compared against the theoretical calculations in [`hand_calcs.md`](files/hand_calcs.md):

| Run | Hand-Calc $\Delta P_t$ | CFD $\Delta P$ | Difference |
| :--- | :---: | :---: | :---: |
| **Run 1** (`1.00 m/s`, Implicit) | `289.76 Pa` | **`307.95 Pa`** | `+6.3%` (`+18.19 Pa`) |
| **Run 2** (`0.33 m/s`, Implicit) | `227.64 Pa` | **`169.70 Pa`** | `-25.5%` (`-57.94 Pa`) |
| **Run 3** (`0.33 m/s`, Explicit) | `227.64 Pa` | **`254.89 Pa`** | `+12.0%` (`+27.25 Pa`) |
 
### 3.4 Key Hydrodynamic & Numerical Observations
- **Clean Bubbling at Core Holes:** Equilateral hole placement produced clean, distinct bubble formation at **26 of the 32 orifices**.
- **Peripheral Coalescence:** Spatial constraints forced **6 holes across 3 peripheral regions** closer together, causing bubbles to laterally coalesce.
- **Weir & Backflow Effects:** The relatively small weir caused a unidirectional shift in liquid holdup, and minor **vapor backflow** occurred through the liquid exit.
- **Startup Stabilization:** Manually lowered the **explicit under-relaxation factors** (`Pressure`, `Momentum`, $k$, and $\omega$) under **Solution Controls** and temporarily switched spatial discretization from **Second Order** to **First Order** to damp initial pressure waves and prevent divergence at the start of the Explicit VOF run.
- **Patching Requirement:** Patching the tray deck and inlet downcomer was necessary because small explicit time steps (`Co ≤ 0.5`) delayed natural liquid arrival across the tray.

*(Part 2 will build on the validated Run 3 hydrodynamics by introducing thermal effects, compressibility and interphase mass transfer and improving the model.)*