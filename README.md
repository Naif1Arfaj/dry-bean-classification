# Exploratory Data Analysis — Iris Dataset

A full exploratory data analysis (EDA) walkthrough on the classic **Iris** dataset:
understanding the data, assessing its quality, cleaning it with justified decisions,
exploring it, visualizing it, and drawing insights and recommendations.

**Author:** Naif Alarfaj

## Overview

The Iris dataset records physical measurements (sepal length/width, petal length/width)
for 150 flowers across three species (*setosa*, *versicolor*, *virginica*). It is a
standard teaching dataset for statistics, EDA, and classification.

This notebook treats the "famously clean" dataset as an opportunity to practice a
disciplined, *documented* analyst workflow rather than a quick pass — every decision
(what to clean, what to leave alone, and why) is written down.

## What's inside

- **Dataset understanding** — purpose, what each row/column represents
- **Initial exploration** — shape, types, summary statistics, first look at records
- **Data quality assessment** — missing values, duplicates, data types, invalid values
- **Exploratory analysis & visualization** — distributions, relationships between features, per-species comparisons
- **Insights and recommendations**

## Data

No external file is required. The notebook loads Iris from **seaborn**, with a
**scikit-learn** fallback so it runs fully offline.

## Getting started

```bash
# (optional) create a virtual environment
python -m venv .venv
source .venv/bin/activate        # on Windows: .venv\Scripts\activate

# install dependencies
pip install -r requirements.txt

# launch the notebook
jupyter notebook Iris_EDA_Project.ipynb
```

## Requirements

See [`requirements.txt`](requirements.txt) — pandas, numpy, matplotlib, seaborn, scikit-learn.
