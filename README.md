# 🏥 Employee Absence Prediction (EWMA + XGBoost)

## The Context
HR Leadership required a predictive, data-driven approach to anticipate medical absences across the manufacturing floor. High absence rates directly impact assembly line capacity, and relying on reactive monthly reporting was no longer sufficient for operations planning.

## The Architecture
This project implements a time-series machine learning pipeline using Python and Pandas. 
Rather than relying on simple linear regression, this model leverages an **Exponentially Weighted Moving Average (EWMA)** to capture recent absence momentum. This weighted trend, along with historical lag features, is then fed into an optimized **XGBoost Regressor** to predict the unique headcount of sick employees for the upcoming month.

## Methodology & Validation
To prevent Data Leakage and prove real-world accuracy, the model utilizes **Out-of-Time Holdout Validation**:
1. **Training Data:** Historical HR absence logs from Jan 2024 to March 2026 (`sickness_data.csv`).
2. **Holdout Set:** Unseen actuals from April 2026 (`sickness_data_april_2026.csv`).

## 📊 Analytical Insights: "The February Effect"
During exploratory data analysis, a sharp, recurring drop in absence volume was observed every February. Rather than an anomaly or a sudden spike in workforce health, this was identified as **The February Effect**—a calendar artifact caused by the month having ~10% fewer working days than January or March. The model successfully learned to account for this calendar-based variance without requiring manual data normalization.

## Results & Business Impact
The model successfully provided both Macro and Micro insights:
* **Department Level:** Accurately forecasted the highest-risk zones (Assembly Line A & B), allowing management to proactively adjust shift buffers.
* **Diagnosis Level:** Predicted the specific volume of common ailments (e.g., Dyspepsia, Viral Fever), allowing the onsite medical clinic to optimize inventory and preventive health campaigns for April 2026.

## Tech Stack
* Python (Pandas, NumPy)
* XGBoost
* Matplotlib (Custom Cyberpunk Visualizations)
* Jupyter Notebook