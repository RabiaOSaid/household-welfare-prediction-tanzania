# Explainable Machine Learning for Household Welfare Prediction: Evidence from Tanzania’s National Panel Survey

## Overview

This repository contains the analytical code supporting the study **“Explainable Machine Learning for Household Welfare Prediction: Evidence from Tanzania’s National Panel Survey.”**

The study develops and evaluates explainable machine learning models to predict household economic welfare using non-consumption household characteristics from Tanzania’s National Panel Survey (NPS) 2020/21, Wave 5.

The outcome variable is the natural logarithm of real total consumption expenditure per adult equivalent per 28 days.

## Analytical Workflow

The analytical workflow includes:

- Data preparation and household-level feature engineering.
- Predictor screening and target-leakage auditing.
- Machine learning model development and hyperparameter optimisation.
- Five-fold cross-validation and held-out model evaluation.
- Global and local SHAP explanations.
- Predictor sensitivity analysis.
- Population subgroup performance and prediction error analysis.
- Survey-weighted model evaluation.

## Repository Structure

- `NPS_Household_Welfare_Prediction.ipynb` — analytical notebook supporting the manuscript.
- `requirements.txt` — required Python dependencies.
- `README.md` — research overview and reproducibility instructions.
- `.gitignore` — excludes raw data and generated household-level files.
- `LICENSE` — software licensing information.

## Study Configuration

| Parameter | Description |
|---|---:|
| Data source | Tanzania NPS 2020/21, Wave 5 |
| Total households | 4,709 |
| Initial candidate predictors | 123 |
| Core predictors | 109 |
| Restricted sensitivity predictors | 102 |
| Extended sensitivity predictors | 110 |
| Training households | 3,767 |
| Testing households | 942 |
| Training and testing split | 80:20 |
| Cross-validation | Five-fold |
| Random seed | 42 |

## Data Availability

The authors do not have permission to share the data used in this study. Therefore, raw survey microdata and derived household-level datasets are not included in this repository.

Researchers interested in reproducing the analysis should obtain authorised access to Tanzania’s National Panel Survey (NPS) 2020/21, Wave 5, through the relevant data provider and comply with the applicable data-use conditions.

## Reproducibility

1. Create and activate a Python 3.12 environment.

2. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Obtain the authorised NPS datasets and configure the data paths specified in the notebook.

4. Open `NPS_Household_Welfare_Prediction.ipynb` in Jupyter Notebook.

5. Restart the kernel and execute the notebook sequentially.

## Authors

- Rabia Omar Said (Corresponding Author)
- Abubakar Diwani Bakari
- Abdi T. Abdalla

## Institutional Affiliation

Department of Computer Science and Information Technology  
School of Computing, Communication and Media Studies  
The State University of Zanzibar (SUZA)  
P.O. Box 146, Zanzibar, Tanzania

## Correspondence

rabia.said@suza.ac.tz

## Citation

Citation details will be provided upon publication of the manuscript.

## Licence and Data Responsibility

The software licence applies only to the analytical code provided in this repository. It does not extend to the original survey data or derived household-level datasets. Users are responsible for complying with the applicable data access, confidentiality, and usage conditions.

The source code may be reused subject to the repository licence. The NPS microdata remain governed by the conditions imposed by their data provider and are not covered by the code licence.
