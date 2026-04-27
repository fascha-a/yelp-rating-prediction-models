# Yelp Rating Prediction Models

## Project Overview
This project builds and compares multiple statistical learning models to predict Yelp review star ratings.

The workflow uses structured review features and evaluates model performance with validation-set Mean Squared Error (MSE).

## Methods Implemented
- Linear Regression
- Ridge Regression
- Lasso Regression
- Principal Components Regression (PCR)
- Partial Least Squares (PLS)

## Data
- `train_yelp.csv`: Training dataset for model development and validation.
- `test_yelp.csv`: Test dataset for out-of-sample prediction.

## Repository Contents
- `project_R_FaschaAryasa.Rmd`: Main analysis script in R Markdown.
- `Project_FaschaAryasa.docx`: Written project report.
- `Project_FaschaAryasa.pdf`: Exported report/PDF version.
- `train_yelp.csv`, `test_yelp.csv`: Input datasets.

## How to Run
1. Open `project_R_FaschaAryasa.Rmd` in RStudio.
2. Install required packages used in the script (`tidyverse`, `caret`, `glmnet`, `pls`).
3. Run the analysis cells/chunks in order.
4. Compare validation MSE across methods to identify the strongest model.

## Notes
This repository is presented as a standalone analytics project with course-specific framing removed from repo-level metadata.
