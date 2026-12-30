# 🏥 Employee Absence Prediction (EWMA + XGBoost)

> **Data notice:** All data in this repository is simulated. Employee IDs, departments, dates, and diagnoses were generated with a script and do not describe real people or a real company. The results below show how the pipeline works, not real-world accuracy.

## The Context
High absence rates directly affect assembly line capacity, and reactive monthly reporting gives operations little time to plan. This project demonstrates how a manufacturer could forecast medical absences one month ahead.

## The Architecture
This project implements a time-series machine learning pipeline using Python and Pandas. 
Rather than relying on simple linear regression, this model leverages an **Exponentially Weighted Moving Average (EWMA)** to capture recent absence momentum. This weighted trend, along with historical lag features, is then fed into an optimized **XGBoost Regressor** to predict the unique headcount of sick employees for the upcoming month.

## Methodology & Validation
The model is tested on a separate simulated month that is not used in training:
1. **Training Data:** Simulated absence records from Jan 2024 to March 2026 (`sickness_data.csv`).
2. **Holdout Set:** Simulated absence records for April 2026 (`sickness_data_april_2026.csv`).

## 📊 Analytical Insights: "The February Effect"
Absence volume drops every February in the simulated data. This is a calendar effect: February has about 10% fewer days than January or March, so fewer cases are recorded. It is a useful reminder to check the number of days in a month before reading a drop as better workforce health.

## What the Output Shows
* **Department Level:** Predicted and simulated absences compared for each of the 8 departments. With real data, this could support shift planning.
* **Diagnosis Level:** Predicted case volume for each illness category. With real data, this could help an onsite clinic plan its inventory.

## Tech Stack
* Python (Pandas, NumPy)
* XGBoost
* Matplotlib (Custom Cyberpunk Visualizations)
* Jupyter Notebook
