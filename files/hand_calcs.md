# Tray 8 Sieve-Tray Design, Scaling & Pressure Drop Calculations

**System:** Binary Ethanol–Water Distillation Column (DWSIM, NRTL, Tray 8)

---

## 1. Input Basis

| Parameter | Symbol | Value | Units |
| :--- | :---: | :---: | :---: |
| Full-scale column diameter | $D$ | $1.78555$ | $\text{m}$ |
| Vapor mass flow rate | $\dot{m}_V$ | $4.048$ | $\text{kg/s}$ |
| Liquid mass flow rate | $\dot{m}_L$ | $2.574$ | $\text{kg/s}$ |
| Downcomer area fraction (each) | $A_d / A_T$ | $0.10$ | — |
| Full-scale weir length | $l_w$ | $1.2963$ | $\text{m}$ |
| Vapor density | $\rho_V$ | $1.343$ | $\text{kg/m}^3$ |
| Liquid density | $\rho_L$ | $762.57$ | $\text{kg/m}^3$ |
| Surface tension | $\sigma$ | $0.031855$ | $\text{N/m}$ |
| Orifice (hole) diameter | $d_h$ | $0.002$ | $\text{m}$ ($2\text{ mm}$) |
| Plate thickness | $t_p$ | $0.001$ | $\text{m}$ ($1\text{ mm}$) |
| Fractional hole area | $\phi = A_h / A_a$ | $0.10$ | — |
| Orifice discharge coefficient | $C_0$ | $0.78$ *(range: $0.77\text{–}0.79$)* | — |
| Gravitational acceleration | $g$ | $9.81$ | $\text{m/s}^2$ |
| Weir height (assumed equal for DWSIM & CFD) | $h_w$ | $0.010$ | $\text{m}$ ($10\text{ mm}$) |
| Total patched liquid height in CFD | $h_{\text{total,CFD}}$ | $0.026$ | $\text{m}$ ($26\text{ mm}$) |

---
*Note: Because the internal weir height is not explicitly reported by the DWSIM column output, $h_w = 10\text{ mm}$ is assumed for the full-scale reference tray to keep the baseline directly comparable to the $40\text{ mm}$ CFD geometry. For the Ansys Fluent simulations, the liquid region was patched to a total height of $26\text{ mm}$ above the tray deck (based on the DWSIM $h_{ow}$ scale rather than the downscaled $h_{ow,s} = 1.00\text{ mm}$).*

## 2. Full-Scale Tray Geometry, Flows & Design Velocities

### 2.1 Tray Areas (Two 10% Downcomers)

$$A_T = \frac{\pi D^2}{4} = \frac{\pi (1.78555)^2}{4} = 2.5040\text{ m}^2$$

$$A_d = 0.10\,A_T = 0.10(2.5040) = 0.2504\text{ m}^2 \quad (\text{each downcomer})$$

$$A_a = A_T - 2A_d = 2.5040 - 2(0.2504) = 2.0032\text{ m}^2 \quad (\text{active bubbling area})$$

$$A_h = \phi\,A_a = 0.10(2.0032) = 0.2003\text{ m}^2 \quad (\text{total hole area})$$

*Weir geometry check:* A circular segment equal to $10\%$ of $A_T$ has chord length $l_w = 1.2974\text{ m}$, matching the DWSIM value of $1.2963\text{ m}$ within $0.08\%$.

### 2.2 Volumetric Flow Rates

$$Q_V = \frac{\dot{m}_V}{\rho_V} = \frac{4.048}{1.343} = 3.0141\text{ m}^3/\text{s}$$

$$Q_L = \frac{\dot{m}_L}{\rho_L} = \frac{2.574}{762.57} = 3.3754 \times 10^{-3}\text{ m}^3/\text{s}$$

### 2.3 Design Velocities

$$v_a = \frac{Q_V}{A_a} = \frac{3.0141}{2.0032} = 1.5047\text{ m/s} \quad (\text{superficial vapor velocity over active area})$$

$$v_h = \frac{v_a}{\phi} = \frac{1.5047}{0.10} = 15.047\text{ m/s} \quad (\text{vapor velocity through orifices})$$

$$v_{L,\text{dc}} = \frac{Q_L}{A_d} = \frac{3.3754 \times 10^{-3}}{0.2504} = 0.0135\text{ m/s} \quad (\text{downcomer liquid velocity})$$

---

## 3. Geometric Scaling to the 40 mm CFD Tray

Holding $d_h = 2\text{ mm}$, $t_p = 1\text{ mm}$, $\phi = 0.10$, and two $10\%$ downcomers constant, selecting a scaled diameter $D_s = 40\text{ mm}$ ($0.040\text{ m}$) gives an exact integer hole count:

$$A_{T,s} = \frac{\pi (0.040)^2}{4} = 1256.64\text{ mm}^2$$

$$A_{d,s} = 0.10\,A_{T,s} = 125.66\text{ mm}^2, \qquad A_{a,s} = 0.80\,A_{T,s} = 1005.31\text{ mm}^2$$

$$a_h = \frac{\pi d_h^2}{4} = \frac{\pi (2)^2}{4} = 3.1416\text{ mm}^2$$

$$n_h = \frac{\phi\,A_{a,s}}{a_h} = \frac{0.10(1005.31)}{3.1416} = 32.00\text{ holes}$$

$$A_{h,s} = 32 \times 3.1416 = 100.53\text{ mm}^2 \implies \phi = \frac{A_{h,s}}{A_{a,s}} = 0.1000\ (\text{exact})$$

### Scale Factors & Scaled Boundary Conditions

$$\text{Linear scale factor} = \frac{D_s}{D} = \frac{0.040}{1.78555} = 0.02240 \quad (1 : 44.64)$$

$$\text{Area scale factor} = \frac{A_{a,s}}{A_a} = \left(\frac{D_s}{D}\right)^2 = 5.0185 \times 10^{-4} \quad (1 : 1992.6)$$

$$l_{w,s} = l_w \left(\frac{D_s}{D}\right) = 1.2963(0.02240) = 0.02904\text{ m} \quad (29.04\text{ mm})$$

Area-scaling the mass flow rates preserves $v_a$, $v_h$, and $v_{L,\text{dc}}$ identically:

$$\dot{m}_{V,s} = 4.048 \times 5.0185 \times 10^{-4} = 2.031 \times 10^{-3}\text{ kg/s} \quad (Q_{V,s} = 1.513 \times 10^{-3}\text{ m}^3/\text{s})$$

$$\dot{m}_{L,s} = 2.574 \times 5.0185 \times 10^{-4} = 1.292 \times 10^{-3}\text{ kg/s} \quad (Q_{L,s} = 1.694 \times 10^{-6}\text{ m}^3/\text{s})$$

---

## 4. Liquid Crest Height over the Weir ($h_{ow}$) & CFD Patch Height

Using the SI **Francis Weir formula**:

$$h_{ow} = \left(\frac{Q_L}{1.84\,l_w}\right)^{2/3}$$

### 4.1 Full-Scale DWSIM Tray ($l_w = 1.2963\text{ m}$)

$$h_{ow} = \left(\frac{3.3754 \times 10^{-3}}{1.84 \times 1.2963}\right)^{2/3} = \left(\frac{3.3754 \times 10^{-3}}{2.3852}\right)^{2/3} = (1.4152 \times 10^{-3})^{2/3} = 0.01260\text{ m} = \mathbf{12.60\text{ mm}}$$

### 4.2 Scaled 40 mm CFD Tray ($l_{w,s} = 0.02904\text{ m}$)

* **Theoretical area-scaled crest height:**
  $$h_{ow,s} = \left(\frac{1.6940 \times 10^{-6}}{1.84 \times 0.02904}\right)^{2/3} = \left(\frac{1.6940 \times 10^{-6}}{0.05343}\right)^{2/3} = (3.1703 \times 10^{-5})^{2/3} = 0.001002\text{ m} = \mathbf{1.00\text{ mm}}$$

* **Applied CFD Initial Patch Height:** Rather than initializing with the theoretical $11.00\text{ mm}$ ($h_w + h_{ow,s}$), the Ansys Fluent liquid zone was patched using the DWSIM $h_{ow}$ scale, giving a **total initial liquid height of $h_{\text{total,CFD}} = \mathbf{26.00\text{ mm}}$ ($0.026\text{ m}$)**. This $26\text{ mm}$ height is used in Section 7 for direct CFD pressure-drop validation.

---

## 5. Dimensionless Numbers (Orifice Scale, $d_h = 0.002\text{ m}$)

All three numbers use the orifice diameter $d_h = 0.002\text{ m}$ as the characteristic length because $d_h$ is kept unscaled between the full-scale tray and the $40\text{ mm}$ CFD geometry.

### 5.1 Bond Number ($Bo$) — Gravity vs. Surface Tension

$$Bo = \frac{(\rho_L - \rho_V)\,g\,d_h^2}{\sigma}$$

$$Bo = \frac{(762.57 - 1.343)(9.81)(0.002)^2}{0.031855} = \frac{761.23 \times 9.81 \times 4 \times 10^{-6}}{0.031855} = \frac{0.02987}{0.031855} = \mathbf{0.94}$$

*Note:* $Bo$ depends only on fluid properties and $d_h$, so it is identical across all operating velocities. Because $Bo \approx 1$, buoyancy and surface tension are comparable at the orifices—justifying leaving $d_h = 2\text{ mm}$ unscaled.

### 5.2 Froude Number ($Fr_h$) — Vapor Inertia vs. Gravity

$$Fr_h = \frac{v_h}{\sqrt{g\,d_h}}, \qquad \text{where } \sqrt{g\,d_h} = \sqrt{9.81 \times 0.002} = \sqrt{0.01962} = 0.14007\text{ m/s}$$

* **Design basis ($v_a = 1.5047\text{ m/s},\ v_h = 15.047\text{ m/s}$):**
  $$Fr_h = \frac{15.047}{0.14007} = \mathbf{107.42}$$

* **CFD Run 1 — Implicit ($v_a = 1.000\text{ m/s},\ v_h = 10.000\text{ m/s}$):**
  $$Fr_h = \frac{10.000}{0.14007} = \mathbf{71.39}$$

* **CFD Runs 2 & 3 ($v_a = 0.330\text{ m/s},\ v_h = 3.300\text{ m/s}$):**
  $$Fr_h = \frac{3.300}{0.14007} = \mathbf{23.56}$$

### 5.3 Weber Number ($We_h$) — Vapor Inertia vs. Surface Tension

$$We_h = \frac{\rho_V\,v_h^2\,d_h}{\sigma}$$

* **Design basis ($v_a = 1.5047\text{ m/s},\ v_h = 15.047\text{ m/s}$):**
  $$We_h = \frac{1.343 \times (15.047)^2 \times 0.002}{0.031855} = \frac{0.6081}{0.031855} = \mathbf{19.09}$$

* **CFD Run 1 — Implicit ($v_a = 1.000\text{ m/s},\ v_h = 10.000\text{ m/s}$):**
  $$We_h = \frac{1.343 \times (10.000)^2 \times 0.002}{0.031855} = \frac{0.2686}{0.031855} = \mathbf{8.43}$$

* **CFD Runs 2 & 3 ($v_a = 0.330\text{ m/s},\ v_h = 3.300\text{ m/s}$):**
  $$We_h = \frac{1.343 \times (3.300)^2 \times 0.002}{0.031855} = \frac{0.02925}{0.031855} = \mathbf{0.92}$$

*Physical takeaway:* At $v_a = 1.505$ and $1.00\text{ m/s}$, $We_h \gg 1$ (vapor inertia dominates, driving lifting/entrainment). Dropping to $v_a = 0.33\text{ m/s}$ lowers $We_h$ to $0.92$, shifting the tray into a surface-tension-stabilized bubbling regime.

---

## 6. Empirical Aeration Factor ($\beta$)

Using the **Fair & Bolles empirical correlation** (as implemented in DWSIM):

$$\beta = 0.5 + 0.48\,\exp\!\left(-1.4\,F_{va}\right), \qquad \text{where } F_{va} = v_a\sqrt{\rho_V} = v_a\sqrt{1.343} = 1.1589\,v_a\ \left[\frac{\text{kg}^{1/2}}{\text{m}^{1/2}\cdot\text{s}}\right]$$

### 6.1 Design Basis ($v_a = 1.5047\text{ m/s}$)

$$F_{va} = 1.5047 \times 1.1589 = 1.7437$$

$$\beta = 0.5 + 0.48\,\exp\!\left(-1.4 \times 1.7437\right) = 0.5 + 0.48\,\exp(-2.4412) = 0.5 + 0.48(0.0871) = \mathbf{0.5418}$$

### 6.2 CFD Run 1 — Implicit ($v_a = 1.000\text{ m/s}$)

$$F_{va} = 1.000 \times 1.1589 = 1.1589$$

$$\beta = 0.5 + 0.48\,\exp\!\left(-1.4 \times 1.1589\right) = 0.5 + 0.48\,\exp(-1.6224) = 0.5 + 0.48(0.1974) = \mathbf{0.5948}$$

### 6.3 CFD Runs 2 & 3 ($v_a = 0.330\text{ m/s}$)

$$F_{va} = 0.330 \times 1.1589 = 0.3824$$

$$\beta = 0.5 + 0.48\,\exp\!\left(-1.4 \times 0.3824\right) = 0.5 + 0.48\,\exp(-0.5354) = 0.5 + 0.48(0.5854) = \mathbf{0.7810}$$

---

## 7. Theoretical Tray Pressure Drop ($\Delta P_t$)

Total tray pressure drop is the sum of three components:

$$\Delta P_t = \Delta P_d + \Delta P_L + \Delta P_\sigma$$

Equivalent head in millimeters of clear tray liquid is obtained using:

$$\rho_L g = 762.57 \times 9.81 = 7480.81\text{ Pa/m} = 7.4808\text{ Pa/mm liquid}$$

---

### 7.1 Dry-Tray Pressure Drop ($\Delta P_d$)

$$\Delta P_d = \frac{\rho_V\,v_h^2}{2\,C_0^2}, \qquad \text{with } C_0 = 0.78 \implies 2\,C_0^2 = 2(0.78)^2 = 1.2168$$

*(Over $C_0 = 0.77\text{–}0.79$, $\Delta P_d$ varies by approximately $\pm 2.6\%$.)*

* **Design basis ($v_h = 15.047\text{ m/s}$):**
  $$\Delta P_d = \frac{1.343 \times (15.047)^2}{1.2168} = \frac{304.06}{1.2168} = \mathbf{249.88\text{ Pa}}$$

* **CFD Run 1 — Implicit ($v_h = 10.000\text{ m/s}$):**
  $$\Delta P_d = \frac{1.343 \times (10.000)^2}{1.2168} = \frac{134.30}{1.2168} = \mathbf{110.37\text{ Pa}}$$

* **CFD Runs 2 & 3 ($v_h = 3.300\text{ m/s}$):**
  $$\Delta P_d = \frac{1.343 \times (3.300)^2}{1.2168} = \frac{14.625}{1.2168} = \mathbf{12.02\text{ Pa}}$$

---

### 7.2 Aerated Liquid Hydrostatic Head ($\Delta P_L$)

$$\Delta P_L = \beta\,\rho_L\,g\,h_{\text{total}}$$

First compute the clear-liquid hydrostatic term $\rho_L g h_{\text{total}}$:

* **Full-scale DWSIM ($h_w + h_{ow} = 10.00 + 12.60 = 22.60\text{ mm} = 0.022605\text{ m}$):**
  $$\rho_L g (h_w + h_{ow}) = 7480.81 \times 0.022605 = 169.10\text{ Pa}$$

* **Scaled 40 mm CFD tray ($h_{\text{total,CFD}} = 26.00\text{ mm} = 0.026\text{ m}$, patched height):**
  $$\rho_L g h_{\text{total,CFD}} = 7480.81 \times 0.026 = \mathbf{194.50\text{ Pa}}$$

Multiplying by each case's empirical aeration factor $\beta$:

* **Full-scale DWSIM ($v_a = 1.5047\text{ m/s},\ \beta = 0.5418$):**
  $$\Delta P_L = 0.5418 \times 169.10 = \mathbf{91.62\text{ Pa}}$$

* **Scaled 40 mm Design ($v_a = 1.5047\text{ m/s},\ \beta = 0.5418,\ h_{\text{total}} = 26\text{ mm}$):**
  $$\Delta P_L = 0.5418 \times 194.50 = \mathbf{105.38\text{ Pa}}$$

* **CFD Run 1 — Implicit ($v_a = 1.000\text{ m/s},\ \beta = 0.5948,\ h_{\text{total}} = 26\text{ mm}$):**
  $$\Delta P_L = 0.5948 \times 194.50 = \mathbf{115.68\text{ Pa}}$$

* **CFD Runs 2 & 3 ($v_a = 0.330\text{ m/s},\ \beta = 0.7810,\ h_{\text{total}} = 26\text{ mm}$):**
  $$\Delta P_L = 0.7810 \times 194.50 = \mathbf{151.91\text{ Pa}}$$

---

### 7.3 Surface Tension (Bubble-Formation) Pressure Drop ($\Delta P_\sigma$)

Using the Young–Laplace pressure across a circular orifice of diameter $d_h$ (identical for all cases):

$$\Delta P_\sigma = \frac{4\sigma}{d_h} = \frac{4 \times 0.031855}{0.002} = \frac{0.12742}{0.002} = \mathbf{63.71\text{ Pa}}$$

---

### 7.4 Total Pressure Drop ($\Delta P_t$)

* **Full-scale DWSIM ($v_a = 1.5047\text{ m/s},\ h_{\text{total}} = 22.60\text{ mm}$):**
  $$\Delta P_t = 249.88 + 91.62 + 63.71 = \mathbf{405.21\text{ Pa}} \qquad \left(\frac{405.21}{7.4808} = \mathbf{54.17\text{ mm liquid}}\right)$$

* **Scaled 40 mm Design ($v_a = 1.5047\text{ m/s},\ h_{\text{total}} = 26.00\text{ mm}$):**
  $$\Delta P_t = 249.88 + 105.38 + 63.71 = \mathbf{418.97\text{ Pa}} \qquad \left(\frac{418.97}{7.4808} = \mathbf{56.01\text{ mm liquid}}\right)$$

* **CFD Run 1 — Implicit ($v_a = 1.000\text{ m/s},\ h_{\text{total}} = 26.00\text{ mm}$):**
  $$\Delta P_t = 110.37 + 115.68 + 63.71 = \mathbf{289.76\text{ Pa}} \qquad \left(\frac{289.76}{7.4808} = \mathbf{38.73\text{ mm liquid}}\right)$$

* **CFD Runs 2 & 3 ($v_a = 0.330\text{ m/s},\ h_{\text{total}} = 26.00\text{ mm}$):**
  $$\Delta P_t = 12.02 + 151.91 + 63.71 = \mathbf{227.64\text{ Pa}} \qquad \left(\frac{227.64}{7.4808} = \mathbf{30.43\text{ mm liquid}}\right)$$

---

## 8. Summary Table ($Bo = 0.94$, $\Delta P_\sigma = 63.71\text{ Pa}$)

| Case | $v_a$ (m/s) | $v_h$ (m/s) | $Fr_h$ | $We_h$ | $\beta$ | $\Delta P_d$ (Pa) | $\Delta P_L$ (Pa) | **Total $\Delta P_t$ (Pa)** | **Head (mm liq.)** |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Full-Scale DWSIM** ($h_{\text{total}} = 22.60\text{ mm}$) | 1.505 | 15.05 | 107.42 | 19.09 | 0.542 | 249.88 | 91.62 | **405.21** | **54.17** |
| **Scaled 40 mm Design** ($h_{\text{total}} = 26.00\text{ mm}$) | 1.505 | 15.05 | 107.42 | 19.09 | 0.542 | 249.88 | 105.38 | **418.97** | **56.01** |
| **CFD Run 1 — Implicit** ($h_{\text{total}} = 26.00\text{ mm}$) | 1.000 | 10.00 | 71.39 | 8.43 | 0.595 | 110.37 | 115.68 | **289.76** | **38.73** |
| **CFD Runs 2 & 3** ($h_{\text{total}} = 26.00\text{ mm}$) | 0.330 | 3.30 | 23.56 | 0.92 | 0.781 | 12.02 | 151.91 | **227.64** | **30.43** |