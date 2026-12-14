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
- **Environment:** Google Colab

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

1. Download the Jupyter Notebook (.ipynb) from this repository.
2. Open Google Colab.
3. Upload the notebook to Google Colab.
4. Execute the notebook cells sequentially.
5. Install any required dependencies if prompted by the notebook.
   
**Note:** DEVSIM and its dependencies must be installed in the Colab runtime before executing the simulation, if they are not already available.

## Project Focus

This project explores numerical semiconductor device modelling, FinFET structural design, electrical characterization and automated extraction of transistor performance parameters.
