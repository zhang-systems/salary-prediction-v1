# Salary Prediction v1 - Linear Regression

An upgraded version of the Salary Prediction project, now using real-world data from Kaggle and Jupyter Notebook for interactive development.

## What's New in v1

- Replaced hand-crafted sample data with real-world Kaggle dataset (30 records)
- Migrated from Python scripts to Jupyter Notebook for interactive analysis
- Improved data visualizations with custom styling
- Added detailed model evaluation with R² and MSE metrics

## Project Structure

```
salary-prediction-v1/
├── data/
│   └── Salary_Data.csv
├── results/
│   └── fit.png
├── salary_prediction.ipynb
├── requirements.txt
└── README.md
```

## Dataset

Real-world dataset from [Kaggle](https://www.kaggle.com/datasets/rohankayan/years-of-experience-and-salary-dataset) with 30 employee records:
- `YearsExperience`: Years of work experience (1.1 - 10.5)
- `Salary`: Annual salary ($39,343 - $122,391)

## Model Results

- **Formula**: y = 9423.82 * x + 25321.58
- **R² Score**: 0.9 (model explains 90% of salary variance)
- **MSE**: 49,830,096.86

Every additional year of experience increases salary by approximately $9,424.

## Tech Stack

- **NumPy** - Math operations
- **Pandas** - Data processing
- **Matplotlib** - Data visualization
- **Scikit-learn** - Machine learning model
- **Jupyter Notebook** - Interactive development

## How to Run

1. Clone this repository
```bash
git clone https://github.com/zhang-systems/salary-prediction-v1.git
cd salary-prediction-v1
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Run the Jupyter Notebook
```bash
jupyter notebook salary_prediction.ipynb
```

## Notebook Workflow

| Cell | Description |
|------|-------------|
| 1 | Import libraries |
| 2 | Load dataset |
| 3 | EDA - Scatter plot |
| 4 | Train model and print formula |
| 5 | Visualize regression line |
| 6 | Evaluate model (R², MSE) |
