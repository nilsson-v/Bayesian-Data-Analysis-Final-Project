# CS-E5710 Bayesian Data Analysis Final Project

## Apartment prices and income in the Helsinki region

Bayesian Data Analysis course project (Aalto University). We model the price per m² of old apartments in Greater Helsinki and nine satellite municipalities, and estimate how strongly prices are associated with residents' median income.

### Data

- **Prices:** Statistics Finland, table 13mu, prices per m² of old dwellings by postal code area, 2025.
- **Income:** Statistics Finland, Paavo (open data by postal code area), median income of inhabitants.
- **Final dataset:** 525 observations (postal code × building type) from 196 postal code areas in 13 municipalities.

### Models

All models are fitted with `brms` on log price per m².

1. **Pooled:** building type, municipality and log income.
2. **Hierarchical:** Model 1 plus a varying intercept per postal code.
3. **Hierarchical with residual SD by building type:** Model 2, with a separate residual SD for each building type. Preferred model based on 10-fold cross-validation.

### Folder structure

```
Project/
├── Project.ipynb   # full analysis
├── data/           # input data (prices and income)
└── fits/           # saved models and cross-validation results (created automatically)
```

### How to run

1. Install the R packages: `brms`, `bayesplot`, `posterior`, `loo`, `priorsense`, `dplyr`, `readr`, `readxl`, `tidyr`, `ggplot2`.
2. Open `Project.ipynb` and set the working directory in the first cell to the project folder.
3. Run the cells in order, one at a time. Fitted models and cross-validation folds are saved in `fits/` and loaded from there on later runs.

The 10-fold cross-validation is slow (especially for Model 3). It saves each fold separately, so if the session stops, rerunning the cell continues from the next unfinished fold.

### Authors

Victor Nilsson, Melinda Viljanen, Sofie Johansson
