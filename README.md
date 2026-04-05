# 👥 HR Analytics Case Study
### *Understanding Employee Attrition Through Data*

---

## 📌 Project Overview

This project performs an **Exploratory Data Analysis (EDA)** on an HR dataset to uncover the key factors that drive employee attrition. By analyzing patterns in satisfaction levels, working hours, promotions, and more, we aim to help organizations **predict and prevent employee turnover**.

---

## 🎯 Objective

> **Why do employees leave?**
> This case study digs deep into HR data to answer this question using data visualization and statistical analysis.

---

## 📂 Dataset

| File | Description |
|------|-------------|
| `employe.csv` | HR dataset containing employee records |
| `HR_Case_Study_.ipynb` | Jupyter Notebook with full analysis |

### 📊 Features in the Dataset

| Column | Description |
|--------|-------------|
| `satisfactoryLevel` | Employee satisfaction score (0–1) |
| `lastEvaluation` | Last performance evaluation score |
| `numberOfProjects` | Number of projects assigned |
| `avgMonthlyHours` | Average monthly working hours |
| `timeSpent.company` | Years spent at the company |
| `workAccident` | Whether employee had a work accident |
| `left` | Whether employee left (1 = Yes, 0 = No) |
| `promotionInLast5years` | Whether promoted in last 5 years |
| `dept` | Department of the employee |
| `salary` | Salary level (low / medium / high) |

---

## 🔍 Key Insights

### 1️⃣ Satisfaction Level is the #1 Predictor
- Employees who left had a **median satisfaction of 0.41** vs **0.68** for those who stayed
- Satisfaction has the strongest correlation with attrition **(−0.35)**

### 2️⃣ Three Types of Employees Who Leave
| Type | Hours | Satisfaction | Reason |
|------|-------|-------------|--------|
| 😔 Unhappy moderate worker | 130–160 hrs | 0.35–0.46 | Feels undervalued |
| 🔥 Burnt-out high performer | 210–280 hrs | 0.75–0.92 | Work-life imbalance |
| 😤 Exploited overworker | 240–310 hrs | < 0.10 | Completely exhausted |

### 3️⃣ Critical Tenure Window
- Most attrition happens between **3 to 5 years**
- Employees who cross **6 years rarely leave**

### 4️⃣ Promotions Significantly Reduce Attrition
- Employees **with promotions** almost never leave
- Very few employees are being promoted — a missed retention opportunity

### 5️⃣ Workload Balance is Essential
- Employees with **too little** work feel disengaged
- Employees with **too much** work feel burnt out
- Optimal workload = key to retention

---

## 📈 Visualizations Used

- ✅ Count Plots — Department, Projects, Promotion analysis
- ✅ Box Plots — Satisfaction vs Left, Time Spent vs Left
- ✅ Scatter Plot — Working Hours vs Satisfaction (cluster analysis)
- ✅ Heatmap — Correlation matrix of all features
- ✅ Histogram — Distribution of satisfaction levels

---

## 🛠️ Tech Stack

![Python](https://img.shields.io/badge/Python-3.x-blue?style=flat&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-lightblue?style=flat&logo=pandas)
![Seaborn](https://img.shields.io/badge/Seaborn-Visualization-teal?style=flat)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Plotting-orange?style=flat)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-orange?style=flat&logo=jupyter)

---

## 💡 Business Recommendations

1. **Monitor satisfaction scores regularly** — it's the strongest attrition signal
2. **Focus retention efforts on the 3–5 year employee window** — highest risk period
3. **Balance workloads** — avoid both underworking and overloading employees
4. **Increase promotion opportunities** — promotions drastically reduce attrition
5. **Use attrition rate % for department comparison** — not raw counts

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/yourusername/HR-Case-Study.git

# Navigate to the folder
cd HR-Case-Study

# Install dependencies
pip install pandas seaborn matplotlib

# Open the notebook
jupyter notebook HR_Case_Study_.ipynb
```

---

## 📁 Project Structure

```
HR-Case-Study/
│
├── 📓 HR_Case_Study_.ipynb    ← Main analysis notebook
├── 📊 employe.csv             ← Dataset
└── 📄 README.md               ← Project documentation
```

---

## 🙋 Author

> Made with ❤️ and data curiosity
> Feel free to ⭐ this repo if you found it helpful!

---

*This project is for educational purposes and demonstrates EDA techniques on HR data.*
