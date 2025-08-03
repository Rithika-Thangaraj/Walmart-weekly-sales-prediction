# Walmart Weekly Sales Forecasting 

This project forecasts weekly sales for Walmart stores using classical time series technique SARIMA. It includes data preprocessing, seasonality analysis, model comparison, and automated forecasting across multiple stores. RMSE is used for model evaluation, and each store's best-performing model is selected individually for improved accuracy.

## Project Highlights
- Store-wise model selection
- SARIMA Model prediction
- RMSE-based evaluation
- Forecast automation across all stores

## Technologies
itertools, math, matplotlib, numpy, pandas, scikit-learn, seaborn, statsmodels, warnings

##  Project Structure

```
Walmart_weekly_sales_prediction/
├── data/
│   └── Walmart_DataSet.csv
├── notebooks/
│   └── Hotel_price_prediction.ipynb
├── Walmart_weekly_sales_prediction.py
├── requirements.txt 
└── README.md
```


##  How to Run
1. Clone the repo
2. Install dependencies: `pip install -r requirements.txt`
3. Open the notebook and run it in Jupyter

---

##  Author

**[Rithika Thangaraj](https://www.linkedin.com/in/rithika-thangaraj-a0a48823a/)**  
Aspiring Data Scientist passionate about applying machine learning to real-world business problems.

---

##  Future Improvements
- Streamlit dashboard
- Model registry
- Real-time API with Flask/FastAPI
