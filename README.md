# Applied Econometrics & Regression Analysis

## Overview
This repository contains a series of applied statistical modeling case studies. The project demonstrates a strong understanding of Ordinary Least Squares (OLS) regression mechanics, the impact of model misspecification via Monte Carlo simulations, and the practical application of regression to real-world housing and public policy data.

All analyses are conducted in Python using Jupyter Notebooks, heavily utilizing `statsmodels` for rigorous econometric modeling.

## Technologies & Libraries
* **Language:** Python
* **Data Manipulation:** `pandas`, `numpy`
* **Data Visualization:** `matplotlib`, `seaborn`
* **Econometric Modeling:** `statsmodels`

---

## Case Studies

### 1. Monte Carlo Simulation: Linear vs. Non-Linear DGP
**Objective:** Visualize the sampling distributions of OLS estimators under correct and incorrect model specifications.
* **Approach:** Designed a bivariate simulation generating 2,000 samples. One Data Generating Process (DGP) was strictly linear, while the other was quadratic. Fit a simple linear model to both.
* **Findings:** The simulation visually proves that OLS estimators are unbiased when the model is correctly specified (centered on true parameters). However, fitting a linear model to non-linear data systematically biases the intercept and slope and drastically inflates the residual standard error ($\sigma$), interpreting structural curvature as random noise.

### 2. Real Estate Pricing: Mid City Housing Data
**Objective:** Estimate the pricing structure of residential real estate, accounting for confounding variables and interaction effects.
* **Approach:** Analyzed 128 home sales to determine the premium associated with brick houses and specific neighborhoods.
* **Findings:** 
  * Identified that failing to control for neighborhood quality artificially inflates the value of a brick exterior (omitted variable bias). 
  * Introduced categorical dummy variables and interaction terms to reveal that while brick houses carry a base premium, they command an *additional* $11,000 premium exclusively within the highest-tier neighborhood.
  * Demonstrated model parsimony by combining statistically indistinguishable neighborhoods without sacrificing predictive power ($R^2$ or Residual Standard Error).

### 3. Public Policy Evaluation: Homelessness & Rent Control
**Objective:** Evaluate factors contributing to high rates of homelessness across 50 major US cities.
* **Approach:** Fit a multiple regression model to evaluate conventional explanations (poverty, unemployment, public housing) versus the presence of municipal rent control.
* **Findings:** 
  * The model reveals that traditional factors are statistically insignificant predictors, whereas rent control explains a significant portion of the variance. 
  * Conducted an actual-vs-predicted residual analysis, identifying Worcester, MA as a massive outlier. 
  * Contextualized the outlier: Worcester lacked formal rent control but enacted severe "growth control" (building moratoriums). This provided strong evidence that the underlying economic driver of homelessness in this dataset is artificially restricted housing supply, whether via price ceilings (rent control) or quantity limits (moratoriums).

## How to Run
1. Clone the repository.
2. Ensure the datasets (`MidCity.txt`, `homeless.txt`) are located in the `data/` directory.
3. Install dependencies: `pip install -r requirements.txt`
4. Run `main.ipynb` in Jupyter or VS Code.