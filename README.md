# WindTunnel‑AeroDesigns — CFD Airfoil Study

!file:///C:/Users/Ronal/OneDrive%20-%20University%20of%20Arkansas/Documents/Wind%20Tunnel%20Portfolio%20Assets/airfoil/velocity%202d%20color%20contour%20-%20Copy%20-%20Copy.png

## Overview
This repository contains the computational fluid dynamics (CFD) analysis and post-processing datasets for an incompressible 2D airfoil flow study. The objective is to evaluate velocity acceleration, surface pressure distribution, and viscous wake turbulence to establish baseline numerical data for comparison against physical 3D-printed wind tunnel test section experiments.

---

## Key Aerodynamic Results
* **Upper-Surface Flow Acceleration:** Freestream air entering at $U_{\infty} = 4.26\text{ m/s}$ accelerates over the convex upper suction surface, reaching a peak velocity of **$7.324\text{ m/s}$**.
* **Pressure Differential ($\Delta P$):** Captures a strong vertical pressure gradient ($\Delta P \approx 16.3\text{ Pa}$) established between the leading-edge stagnation point (**$+10\text{ Pa}$**) and the upper suction peak (**$-6.3\text{ Pa}$**).
* **Boundary Layer & Wake Behavior:** Modeled boundary layer shear yields a maximum Turbulent Kinetic Energy (TKE) peak of **$0.176\text{ m}^2/\text{s}^2$**, confirming attached flow along the chord length with minimal trailing-edge separation.
* **Line Probe Validation:** Quantified chordwise pressure drops and velocity profiles stored in raw CSV formats for direct numerical comparison.

---

## Computational Methodology & Boundary Conditions

| Parameter | Specification / Value |
| :--- | :--- |
| **Solver Type** | Incompressible RANS (Steady-State) |
| **Turbulence Model** | $k\text{-}\omega\text{ SST}$ (Shear Stress Transport) |
| **Working Fluid** | Air ($\rho = 1.204\text{ kg/m}^3$, $\nu = 1.529 \times 10^{-5}\text{ m}^2/\text{s}$) |
| **Inlet Velocity ($U_{\infty}$)** | $4.26\text{ m/s}$ (Uniform) |
| **Outlet Condition** | Gauge Pressure = $0\text{ Pa}$ |
| **Domain Geometry** | $120\text{ mm} \times 120\text{ mm}$ cross-section ($450\text{ mm}$ extended outlet domain) |
| **Wall Condition** | No-Slip Wall on Airfoil Cutout & Enclosure |

---

## Repository Architecture
```text
├── CAD/       # Geometry exports, native CAD, and technical drawings (STEP/STL/PDF)
├── Mesh/      # Mesh summary, inflation layers, and spatial refinement settings
├── Solver/    # Solver setup parameters, physical models, and boundary condition notes
├── Post/      # High-resolution rendered contours (Velocity, Static Pressure, TKE)
├── Data/      # Raw CSV exports from Highcharts line probes (pressure.csv, velocity.csv)
└── Report/    # Executive engineering report PDF summarizing setup, results, and conclusions

add
