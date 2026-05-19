# fopra

Fortgeschrittenes Praktikum (Advanced Practical Physics) - Lithium-Ion Battery Electrochemical Analysis.

This repository contains data processing pipelines and analytical tools to study the electrochemical performance and degradation behavior of lithium-ion battery electrodes.

## Contents

* **Data Processing (`data-cleaning/`)**: Automated scripts to parse, clean, and standardize raw battery cycling logs for compressed (calendered) and uncalendered electrode materials.
* **Charge-Discharge Curve Analysis (`charge_discharge_curves.py`)**: Tools to visualize cell voltage profiles across multiple charging and discharging cycles.
* **Differential Capacity Analysis (`differential_capacity.py`)**: Computes and plots dQ/dV profiles to track phase transitions, peak shifts, and battery degradation modes.
* **Rate Capability Analysis (`rate_capability.py`)**: Examines electrochemical performance under varying charge and discharge current rates.
* **Visualizations (`visualizations/`)**: Rendered charge-discharge curves, differential capacity profiles, and rate capability plots.

## Installation and Setup

Install the required Python scientific computing packages:

```bash
pip install numpy pandas matplotlib
```

## Usage

To run the differential capacity peak analysis:

```bash
python differential_capacity.py
```

To visualize the charging and discharging curves:

```bash
python charge_discharge_curves.py
```
