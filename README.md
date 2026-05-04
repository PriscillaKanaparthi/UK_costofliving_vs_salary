# UK Salary vs Cost of Living Analysis (2010–2024)

## 📊 Project Overview
This project analyzes the relationship between salaries and cost of living across UK cities from 2010 to 2024. The goal is to understand whether income growth has kept pace with rising living expenses and how affordability varies across regions and city tiers.

Rather than only looking at salary levels, this project builds a **real-world affordability model** by comparing income against estimated monthly and annual living costs.

---

## 🎯 Objectives
- Analyse salary distribution across UK cities and regions  
- Estimate real monthly and annual living costs  
- Measure financial pressure using savings gap analysis  
- Identify affordability differences across city tiers  
- Use machine learning to understand key drivers of affordability  

---

## 📁 Dataset Features
Key variables include:

- Salary (gross & net)
- Cost of living index
- Rent (city center & outside center)
- Groceries and transport costs
- Population estimates
- National wage benchmarks
- City classification (tier, region)

---

## 🛠️ Tools & Technologies
- Python 🐍
- Pandas & NumPy
- Matplotlib & Seaborn
- Scikit-learn (Machine Learning)
- Jupyter Notebook

---

## 📊 Key Features Engineering
- **Total Monthly Expenses** = Rent + Groceries + Transport + Meals  
- **Annual Expenses** = Monthly Expenses × 12  
- **Annual Savings Gap** = Salary − Expenses  
- **Affordability Analysis** across cities and time  

---

## 📈 Key Insights
- Salaries alone do not guarantee affordability  
- Rent is the biggest driver of financial pressure  
- Many cities show only a small savings buffer after expenses  
- Cost of living increases reduce real disposable income  
- Affordability varies significantly across UK regions and city tiers  

---

## 🤖 Machine Learning Approach
A Random Forest Regressor was used to understand key drivers of affordability.

### Model Performance:
- R² Score: ~0.98  
- MAE: ~0.017  
- RMSE: ~0.022  

> Note: High performance is expected as affordability is strongly dependent on structured economic variables (salary + cost components).

---

## 📊 Key Visualisations
- Salary vs Expenses comparison  
- Savings gap over time  
- City-level affordability analysis  
- Feature importance from ML model  

---

## 💡 Business Value
This analysis helps understand:
- Real cost-of-living pressure across UK cities  
- Financial resilience of average earners  
- Regional inequality in affordability  
- Economic trends affecting urban living standards  

---

## 🚀 Key Takeaway
> “Affordability is not defined by salary alone, but by the remaining financial buffer after essential living costs.”

---

## 📌 Future Improvements
- Add inflation-adjusted salary analysis  
- Build interactive dashboard (Streamlit / Power BI)  
- Forecast affordability trends for 2026+  
- Include housing price index integration  

---

## 👨‍💻 Author
**Priscilla**  
Aspiring Data Analyst / Data Scientist  
