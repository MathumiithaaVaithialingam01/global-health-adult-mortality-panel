# Determinants of Global Adult Mortality: A Cross-Country Panel Analysis

## Project Overview
This project analyzes global adult mortality trends from 2000 to 2023 using a large-scale cross-country panel dataset. The study examines how health-system capacity, disease burden, and socioeconomic factors influence male and female adult mortality over time. By applying fixed-effects panel models with lagged predictors, the project identifies key determinants of mortality while controlling for unobserved country characteristics and global shocks.

## Tools & Technologies
Statistical Software: Stata
Techniques & Methods:
Panel Data Econometrics
Time-Series & Longitudinal Analysis
Fixed Effects & Random Effects Models
Hausman Specification Tests
Log-Transformations & Lagged Variables
Visualization: Histograms, Scatter Plots, Line Charts

## Key Methods
Imported and reshaped wide-format global health data into a balanced panel structure
Cleaned and standardized indicators with consistent variable naming
Conducted exploratory data analysis (EDA) using distributions, trends, and scatter plots
Declared panel structure and validated missingness across countries and years
Estimated multiple econometric models:
Pooled OLS (baseline)
Fixed Effects (FE)
Random Effects (RE)
Applied Hausman tests to select the appropriate specification
Used log-transformed mortality outcomes for interpretability
Introduced one-year lagged predictors to reduce simultaneity and reflect delayed health effects

## Modeling Strategy
The final and preferred specification uses two-way fixed effects with lagged predictors, allowing the analysis to:
Compare each country to itself over time
Control for unobserved country-specific characteristics
Capture global shocks through year fixed effects
Interpret coefficients as percentage changes in mortality
Separate models were estimated for male and female adult mortality to capture gender-specific dynamics.

## Key Findings
Global adult mortality declined steadily from 2000 to 2023, but large cross-country disparities remain
Male mortality is more strongly influenced by behavioral and injury-related risk factors (alcohol, road injuries, suicide)
Female mortality is more closely linked to disease burden, particularly cardiovascular disease (CVD)
Health-system capacity (hospital beds, sanitation access) plays a protective role, especially for males
Lagged models provide the strongest fit, supporting delayed effects of health investments

## Files Included
GLOBAL HEALTH PANEL code.do – Complete Stata do-file (import, cleaning, EDA, modeling)
Data.csv – Cleaned panel dataset
Graphs – Exported figures and model visuals

## Skills Demonstrated
Panel Data & Time-Series Analysis
Econometric Modeling (FE, RE, Hausman Tests)
Data Cleaning & Reshaping (Wide ↔ Long)
Statistical Interpretation & Policy Analysis
Visualization & Exploratory Data Analysis
Research Documentation & Team Collaboration

## Summary
This project demonstrates the application of advanced panel-data econometric techniques to real-world global health data. By combining long-run time-series trends, fixed-effects modeling, and lagged predictors, the analysis provides robust, policy-relevant insights into the determinants of adult mortality and highlights the importance of gender-specific health interventions.
