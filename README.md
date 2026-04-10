# European Football Injury Severity Analysis (2020–2025)

This repository contains an exploratory data analysis and a baseline machine learning model to classify whether a football injury is **severe** (`> 28 days`).

## Project scope
The objective is to build a simple, interpretable baseline using:
- `player_age`
- `player_position`
- `league`

The notebook is designed as a **portfolio-ready GitHub project** with a clear narrative:
1. Data loading and quality check
2. Cleaning and target engineering
3. Exploratory analysis
4. Baseline classification with logistic regression
5. Model interpretation and conclusions

## Main result
The **balanced logistic regression** performs better than the default version in terms of **recall** and **F1-score**, but the overall signal remains limited. This suggests that more informative variables are needed for stronger predictive performance.

## Repository structure
```text
.
├── data/
│   └── full_dataset_thesis.csv
├── notebooks/
│   └── European_Football_Injury_Analysis_GitHub.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to run
```bash
pip install -r requirements.txt
jupyter notebook
```

Then open:
`notebooks/European_Football_Injury_Analysis_GitHub.ipynb`

## Notes
This project should be interpreted as an **educational baseline** and not as a production-grade injury prediction system.
