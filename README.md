# analysis-on-global-country-macro-data-using-ML


# Global Country Macro Dataset – Machine Learning Regression

##  Introduction
This project focuses on analyzing a *comprehensive macroeconomic dataset* covering 195 countries and 35 features.  
The dataset includes information on population, education, health, environment, and economy, allowing us to study *patterns of global development*.  

By applying regression models and neural networks, we aim to *predict key economic indicators* and understand how various socio-economic factors influence growth and inequality worldwide.

---

##  Project Goals
- Create a clean and standardized dataset for cross-country comparisons.  
- Investigate the relationships between macroeconomic, health, and demographic variables.  
- Train and test different regression models to predict economic outcomes.  
- Compare model performance to determine the most reliable approach.  

---

##  Dataset Overview
- *Entries:* 195 countries  
- *Features:* 35 variables (categorical + numerical)  
- *Examples of features:* GDP, CO₂ emissions, birth rate, unemployment, urban population, education enrollment, life expectancy, etc.  
- *Data status:*  
  - No missing values  
  - Outliers present in features like GDP and population  
  - Multicollinearity handled using *VIF filtering*  

---

##  Exploratory Data Analysis (EDA)
- *Histograms & Pie Charts* – Show distribution of life expectancy and GDP across nations.  
- *Pairplots & Heatmaps* – Reveal correlations (e.g., GDP ↔ education & health; fertility ↔ negative growth).  
- *Boxplots & Countplots* – Highlight variation and inequality across regions.  

*Insights from EDA:*  
- Countries differ drastically in GDP, population, and education.  
- Life expectancy improves with higher GDP and better healthcare.  
- Birth rate and fertility are negatively linked to development indicators.  
- Environmental variables (forest cover, CO₂ emissions) underline sustainability concerns.  

---

##  Models Implemented
| Model                     | Best R² Score |
|----------------------------|---------------|
| Linear Regression          | ~0.71 |
| Decision Tree Regressor    | ~0.81 |
| Random Forest Regressor    | ~0.89 |
| Bagging Regressor          | ~0.88 |
| AdaBoost Regressor         | ~0.87 |
| Gradient Boost Regressor   | ~0.89 |
| XGBoost Regressor          | ~0.89 |
| Artificial Neural Network  | *0.83 (best)* |

---

##  Findings
- *GDP, life expectancy, and education enrollment* are the strongest predictors of growth.  
- *Birth rate and fertility* have an inverse effect on development outcomes.  
- *Ensemble models (Random Forest, XGBoost, Gradient Boosting)* gave excellent accuracy.  
- *ANN (6-5-4-3-1 architecture, 500 epochs)* slightly outperformed XGBoost with *R² = 0.8297*.  

---

##  Conclusion
- Machine learning models can effectively capture global economic patterns.  
- Ensemble algorithms and ANN provide the most consistent predictions.  
- The dataset demonstrates how *health, education, and population dynamics* shape long-term economic performance.  

---

##  Running the Code
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/global-country-regression.git
   cd global-country-regression
