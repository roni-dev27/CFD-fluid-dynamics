# WindTunnel‑AeroDesigns — CFD Airfoil Study

## Overview
This repository contains computational fluid dynamics (CFD) results for a 2D airfoil flow study. The goal is to analyze velocity, pressure, and turbulence behavior around the airfoil and provide data for comparison with physical wind‑tunnel tests.

## Contents
- `CAD/` — geometry exports and reference drawings (STL/STEP)
- `Mesh/` — mesh summary and settings
- `Solver/` — solver input files and boundary condition notes
- `Post/` — contour images (velocity, pressure, TKE) and probe plots
- `Data/` — CSV exports from line probes (pressure.csv, velocity.csv)
- `Report/` — short PDF summarizing setup, results, and conclusions

## Key Results
- Velocity contours show acceleration over the upper surface with peak velocities near the leading edge.
- Pressure contours show a low‑pressure region above the airfoil and a high‑pressure region near the leading edge and underside.
- TKE field highlights wake turbulence and trailing‑edge effects.
- Probe line plots (CSV) quantify pressure dips and velocity peaks along a defined path.

## How to reproduce
1. Import geometry from `CAD/` into your solver.
2. Apply mesh refinement near the airfoil and wake.
3. Use inlet velocity `U_inf = [specify] m/s`, outlet pressure = 0 Pa, and no‑slip wall on the airfoil.
4. Run steady RANS with [turbulence model] or LES for higher fidelity.
5. Export contours and probe CSVs for post‑processing.

## Files to add
- `Post/velocity_contour.png`
- `Post/pressure_contour.png`
- `Post/tke_contour.png`
- `Data/pressure_probe.csv`
- `Data/velocity_probe.csv`
- `Report/CFD_Report.pdf`

## Contact
For questions or collaboration: [YOUR NAME] — [YOUR_EMAIL_HERE]  
Project page: https://portfolio.uark.edu/aerodesigns/ (or link to your site)

