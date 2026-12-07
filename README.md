# BCG X Data Science Job Simulation: Customer Churn

My work for the BCG X Data Science virtual job simulation. The client, **PowerCo**, is an energy utility that wants to understand why its SME customers churn and whether price sensitivity is a driver. The project goes from exploratory analysis through feature engineering to a churn prediction model.

## Tasks

| Folder | Task | What's inside |
|---|---|---|
| [`Task-2`](Task-2) | Exploratory data analysis | Loads client and price data, inspects data types and statistics, and visualises churn across features with stacked bar charts |
| [`Task-3`](Task-3) | Feature engineering | Builds new features from the cleaned data, e.g. the difference between December and January off-peak prices per company, then merges them into the main dataset |
| [`Task-4`](Task-4) | Modelling & evaluation | Trains a **Random Forest classifier** to predict churn and evaluates it with accuracy, precision and recall |

## Data

| File | Description |
|---|---|
| `Task-2/client_data.csv` | Customer data: consumption, forecasts, margins, tenure, channel, gas usage and the `churn` label |
| `Task-2/price_data.csv` | Monthly energy and power prices (off-peak, peak and mid-peak, variable and fixed) per customer |
| `Task-3/clean_data_after_eda.csv` | Cleaned dataset produced after EDA |
| `Task-4/data_for_predictions.csv` | Final feature set used for modelling |

## Results

The Random Forest model in Task 4 achieved:

| Metric | Score |
|---|---|
| Accuracy | 0.904 |
| Precision | 0.833 |
| Recall | 0.055 |

High precision but low recall means the model is reliable when it flags a customer as churning, but misses most churners. That is expected with an imbalanced target, and it is the main area to improve (e.g. class weighting, resampling, or threshold tuning).

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Jupyter

## How to run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook
```

Open the notebooks in order (Task 2 → 3 → 4). Each notebook reads the CSV files in its own folder.

> **Note:** the Task 3 notebook loads `price_data (1).csv`. Copy `Task-2/price_data.csv` into `Task-3/` under that name, or update the filename in the notebook.
