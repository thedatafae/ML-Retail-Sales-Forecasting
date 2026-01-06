# 📈 Retail Sales Forecasting & Inventory Optimization

![Python](https://img.shields.io/badge/Python-3.14-blue?style=for-the-badge&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Library-Scikit--Learn-orange?style=for-the-badge&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

> **Business Value:** A robust ML pipeline that predicts weekly sales volume with **47% accuracy**, improving inventory planning by identifying trend momentum as the primary driver of revenue.

---

## 📌 Executive Summary
Retail data is notoriously noisy. This project moves beyond standard regression techniques by implementing **Time-Series Aggregation** and **Seasonal Feature Engineering**.

* **The Challenge:** Daily transaction data was too stochastic (random) to predict reliably ($R^2 \approx 0.35$).
* **The Pivot:** Aggregated data to a **Weekly** level and engineered seasonality features (Week of Year, Lagged Sales).
* **The Result:** Improved predictive accuracy by **34%** ($R^2 \rightarrow 0.47$) and uncovered that **Discounts** are *not* the primary driver of sales.

---

## 📊 Key Results & Benchmarking

I benchmarked multiple algorithms against a baseline Linear Regression model. The final "Weekly Random Forest" model outperformed all others.

| Model | Granularity | R² Score | Key Insight |
| :--- | :--- | :--- | :--- |
| **Linear Regression** | Daily | 0.35 | Failed to capture non-linear patterns. |
| **Random Forest (Base)** | Daily | 0.34 | Overfitted to noise. |
| **Random Forest (Tuned)** | Daily | 0.36 | Better, but hit a "data ceiling." |
| **Random Forest (Weekly)** | **Weekly** | **0.47** | 🏆 **Success:** Captured seasonal trends. |

### 🔍 Top Business Insights
Using Feature Importance analysis, I discovered what *actually* drives sales:
1.  **Trend is King (59%):** The 4-week rolling average is the strongest predictor. Sales are "sticky"—momentum matters more than daily spikes.
2.  **Seasonality (13%):** The specific Week of the Year is critical.
3.  **The "Discount Myth":** Discounts accounted for **<5%** of predictive power. *Recommendation: Stop eroding margins with aggressive discounts; focus on inventory availability during peak weeks.*
![Feature Importance Chart](https://github.com/thedatafae/ML-Retail-Sales-Forecasting/raw/main/outputs/output.png)

---

## 🛠️ Project Structure
This project is modularized to mimic a production environment:

```text
Retail_Sales_Forecasting/
│
├── 📂 data/                   # Raw and Processed Data (GitIgnored)
│   ├── raw_data.csv
│   └── retail_data_featured.pkl
│
├── 📂 notebooks/              # Jupyter Notebooks
│   ├── 1_EDA_and_Cleaning.ipynb       # Data cleaning & Initial Viz
│   ├── 2_Feature_Engineering.ipynb    # Lag & Trend creation
│   └── 3_Modeling_and_Evaluation.ipynb # Tuning & Final Export
│
├── 📂 models/                 # Serialized Models
│   └── sales_forecasting_model.pkl    # The "Brain" (ready for deployment)
│
├── 📂 outputs/                # Dashboard-Ready CSVs
│   ├── weekly_sales_forecast.csv      # The Hero Chart Data
│   └── final_predictions.csv          # Error Analysis Data
│
└── requirements.txt           # Dependencies
```
---
## 🚀 How to Run

1. **Clone the Repo**
   ```bash
   git clone [https://github.com/thedatafae/ML-Retail-Sales-Forecasting.git](https://github.com/thedatafae/ML-Retail-Sales-Forecasting.git)
    ```
2. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```
3. **Run the Analysis Open notebooks/3_Modeling_and_Evaluation.ipynb to see the model training and evaluation process.**
---
## 🔮 Future Work
- Dashboarding: Currently building a Power BI dashboard to visualize the weekly_sales_forecast.csv vs Actuals.
- Deployment: Plan to serve the model via a Streamlit app for real-time inference.
---
## 👤 Author
**Faizan Ahmed Khan**
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/thedatafae)
