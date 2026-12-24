# Efficiency First: Smarter Energy, Stronger Economy

Data visualization and analysis of how energy use connects to economic growth and public health across 200+ countries, built for the **ASA Data Quest** competition.

**Author:** Muhammad Zaky Taj Aldien

## Overview

Using World Bank WDI data (1990 to 2024), this project asks what the energy transition really means for growth and health, and where policy should focus first. It covers 12 indicators in three groups:

- **Energy & environment:** renewable share, fossil fuel share, energy intensity, PM2.5 exposure
- **Economy:** GDP per capita, GDP growth, industry value added
- **Health:** life expectancy, under-5, infant and adult mortality

## Key Findings

- **Energy efficiency is the strongest signal.** High-income countries use about 35% less energy per dollar of GDP than low-income ones (3.92 vs 6.08 MJ per $).
- **Renewable share alone is misleading.** The aggregate link with GDP is negative (r = -0.36) because low-income countries rely on traditional biomass. Among high-income countries it turns positive (r = +0.19), driven by modern renewables.
- **Fossil dependence barely explains growth.** Correlation with GDP growth is very weak (r = 0.10).
- **Air quality matters more for health** than the renewable share itself.

## Recommendations

1. Prioritize energy efficiency over chasing a higher renewable percentage.
2. Shift toward modern renewables (solar, wind), not traditional biomass.
3. Phase the transition: traditional biomass, then efficient fossil, then modern renewables.
4. Invest in efficiency technology, modern energy infrastructure and economic structure.

## Workflow

Indicator selection, wide-format reshaping, missing-value audit (by indicator, year and country), filtering to 1990 to 2024, global trends, distribution checks, correlation heatmap, income-group comparison, and country time series (Indonesia, China, India, Germany, Brazil, United States).

## Files

- `Visualization_ASA.ipynb`: analysis and visualizations

The dataset (`WDI_clean_long.csv`) is from the World Bank WDI and is not included here.

## Tech Stack

Python, Jupyter, pandas, NumPy, SciPy, scikit-learn, matplotlib, seaborn.
