# Econometric & Machine Learning Policy Pipeline

An econometric and machine learning pipeline processing 13 years of global panel data via the World Bank API. Features include PanelOLS Fixed/Random Effects with diagnostic controls (VIF, Fisher-ADF) alongside high-performance Random Forest and XGBoost architectures achieving over 96% accuracy mapping digital adoption trade-offs against GDP & CO₂ footprint.

## 📁 Key Files
* **`world bank.ipynb`** - Main Jupyter notebook containing data engineering, econometric modeling, and the ML pipeline.
* **`final_panel_dataset.csv`** - Clean, reshaped longitudinal panel dataset (2010–2022).
* **`ML_Feature_Importance_Productivity.png`** - Generated feature importance rankings for the economic model.
* **`ML_Feature_Importance_CO2.png`** - Generated feature importance rankings for the environmental sustainability model.

## 🛠️ Requirements & Tech Stack
* **Languages:** Python
* **Key Libraries:** `linearmodels`, `statsmodels`, `scikit-learn`, `xgboost`, `pandas`, `seaborn`
