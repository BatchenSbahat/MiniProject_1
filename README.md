# Mini-Project #1: From Data Generation to Scientific Analysis

**Course:** Neuroscience Data Analysis with Python

**Due Date:** December 3, 2026

## Overview

This repository contains the code, figures, and documentation for Mini-Project #1:

* **Q1 (`Q1_neural_spikes.ipynb`):** Simulating and analyzing three neural firing patterns—regular, irregular (Poisson), and bursting—over a 5-second recording, including inter-spike interval (ISI) distributions, summary statistics, model validation checks, and cross-realization comparisons.
* **Q2 (`Q2_laptop_analysis.ipynb`):** Exploratory data analysis (EDA) of the laptop market dataset (`data/laptop_price_dataset.csv`), covering data audit and cleaning (`OS_clean`, `Storage type`), analytical investigations (RAM vs. price, storage type vs. price, and weight/CPU frequency vs. price), outlier sensitivity checks, and scientific interpretation.

## Repository Structure

MiniProject_1/
├── README.md
├── requirements.txt
├── AI_USAGE.md
├── Q1_neural_spikes.ipynb
├── Q2_laptop_analysis.ipynb
├── data/
│   └── laptop_price_dataset.csv
└── figures/

## Setup and Reproducibility

**1. Create and activate a virtual environment:**
python -m venv .venv
Windows:
.venv\Scripts\activate
macOS / Linux:
source .venv/bin/activate


**2. Install dependencies:**
pip install -r requirements.txt


**3. Run `Q1_neural_spikes.ipynb` and `Q2_laptop_analysis.ipynb` from top to bottom in a clean kernel. All generated plots are saved under `figures/`.**