# TEAM — Influenza Adaptation (GPU / Parallel Branch)

Adaptation of the **TEAM** (*Transmission of Epidemic Among Membranes*) agent-based simulator to model seasonal influenza dynamics across the 12 provinces of Lombardy, Italy. Originally developed for COVID-19, this version recalibrates epidemiological parameters, integrates strain-specific surveillance data (A(H1N1), A(H3N2), and B), and evaluates elderly-focused vaccination strategies.

## Overview

- **Agent-based membrane computing model**: Simulates daily individual-level stochastic transitions and spatial movements across provinces.
- **Metaheuristic calibration**: Uses Genetic Algorithms (GA), Differential Evolution (DE), and Covariance Matrix Adaptation Evolution Strategy (CMA-ES) to tune 10 core biological and behavioral parameters via a composite weighted objective function.
- **Vaccination campaign analysis**: Supports multi-seed parallel experiments to assess the impact of vaccine coverage, daily capacity, effectiveness bounds, duration, and campaign timing.

## Data

The `data/` folder *(rename if needed)* contains the historical weekly incidence curves for the Lombardy region used as calibration targets across four influenza seasons (**2022–2023** to **2025–2026**), derived from the weekly **Influnews** surveillance reports.

## Getting Started

### 1. Clone the repository

Since the code lives on the `GPU` branch:

```bash
git clone -b GPU https://github.com/kbennnn/TEAM.git
cd TEAM
```

### 2. Install dependencies

It is recommended to use a virtual environment (e.g., `venv` or `conda`):

```bash
python -m venv venv
# On Linux/macOS:
source venv/bin/activate
# On Windows:
venv\Scripts\activate

pip install -r requirements.txt
```

*(Main dependencies: `numpy`, `pandas`, `matplotlib`, `deap`, `cma`.)*

### 3. Run the simulator and experiments

To run the vaccination campaign experiments across multiple seeds in parallel:

```bash
python vaccines_main.py
```

*(To aggregate simulation CSVs and generate comparative figures against the historical Lombardy curves, run `python generate_vaccine_plots.py`.)*

## Reference

If you use this repository, please refer to the original TEAM framework:
- S. Erba, G. Franco, F. Reiff, J. M. Sempere, C. Zandron, *"TEAM - Transmission of Epidemic Among Membranes"*, Array (2026), 100864.