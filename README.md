# 2D FinFET TCAD Simulation Using DEVSIM

## Project Overview

This project focuses on the 2D numerical modelling and electrical characterization of a Fin Field-Effect Transistor (FinFET) using the DEVSIM semiconductor device simulator and Python.

A parameterized FinFET structure is developed to investigate semiconductor device behaviour through drift-diffusion modelling and electrical simulations.

## Objectives

- Develop a parameterized 2D FinFET structure.
- Implement semiconductor doping profiles and drift-diffusion physics.
- Perform linear and saturation drain-current versus gate-voltage (Id–Vg) simulations.
- Investigate the electrical characteristics of the device.
- Automate the extraction of important device figures of merit.

## Tools and Technologies

- **TCAD Simulator:** DEVSIM
- **Programming:** Python
- **Libraries:** NumPy, Matplotlib, SciPy
- **Environment:** Jupyter Notebook / Google Colab (subject to DEVSIM compatibility)

## Simulation Workflow

1. FinFET geometry and structural parameter definition.
2. 2D mesh generation and multi-region device construction.
3. Doping profile definition.
4. Drift-diffusion physics implementation.
5. Adaptive bias ramping and Id–Vg simulations.
6. Automated electrical figure-of-merit extraction.
7. Visualization of device structure and simulation results.

## Extracted Figures of Merit

- ON-state current (Ion)
- OFF-state current (Ioff)
- Threshold voltage (Vth)
- Drain-Induced Barrier Lowering (DIBL)
- Subthreshold Swing (SS)

## Repository Contents

- `finfet_tcad_simulation.ipynb` – Complete simulation notebook.

## How to Run

1. Install a compatible Python environment.
2. Install DEVSIM, NumPy, Matplotlib and SciPy.
3. Open the notebook using Jupyter Notebook.
4. Execute the cells sequentially.

**Note:** DEVSIM installation and execution may depend on the operating system and Python environment.

## Project Focus

This project explores numerical semiconductor device modelling, FinFET structural design, electrical characterization and automated extraction of transistor performance parameters.
