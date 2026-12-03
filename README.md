<p align="right"><b>English</b> · <a href="README.pt-BR.md">Português</a></p>

# Predictive Modeling of Poultry Mortality

PUC-SP extension project (Feb 2026). A machine learning model built with **real data from broiler chicken flocks** of a poultry company to predict mortality.

![Predicting poultry mortality](imagens/aves-esquema.png)

## Data preparation

Before the model came the part nobody sees:

- **11 variables removed due to data leakage.** They only exist after the end of the cycle and would inflate the results.
- Missing value treatment.
- Encoding of categorical variables.

## Models compared

Ranked by mean absolute error (MAE), lower is better:

| # | Model | Role |
|---|---|---|
| 1st | **Elastic Net (L1 + L2)** | lowest error · chosen model |
| 2nd | Lasso (L1) | feature selection |
| 3rd | Ridge (L2) | regularization |
| 4th | Linear Regression | interpretable baseline |

## Key takeaways

In modeling, data preparation matters as much as the algorithm. Being honest about metrics matters too: the R² showed that variables are still missing, and adding them is the next step.

## Structure

```
notebooks/   data preparation, modeling and evaluation
docs/        project documentation
imagens/     README images
```

## Tools

Python · Pandas · Scikit-Learn

## Team

João Pedro Coelho, Kaique Munhoz, Théo Seraphim and Yuri Ivanov · Data Science & AI · PUC-SP
