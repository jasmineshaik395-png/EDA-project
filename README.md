# 🔍 Exploratory Data Analysis (EDA) Project

> **Course:** Data Engineering | **Author:** Jasmine
> **Tools:** Python · Pandas · Matplotlib · Seaborn · Jupyter Notebook

---

## 📌 Project Overview

This project performs a complete **Exploratory Data Analysis** on a Student Performance dataset. We use statistical summaries and rich visualizations to uncover patterns, trends, and key factors influencing academic outcomes.

---

## 🗂️ Project Structure

```
eda-project/
├── data/
│   └── student_performance.csv     # Dataset (150 students, 13 columns)
├── notebooks/
│   └── EDA_Student_Performance.ipynb
├── outputs/
│   ├── eda_dashboard.png           # Full 9-chart EDA dashboard
│   ├── correlation_heatmap.png     # Feature correlation matrix
│   ├── score_distributions.png     # KDE + histogram per subject
│   ├── factor_relationships.png    # Scatter plots with trend lines
│   ├── grade_demographics.png      # Grade by gender & internet access
│   ├── influencing_factors.png     # Top factors correlated with score
│   └── eda_report.txt              # Full statistical report
├── eda_analysis.py                 # Main EDA script
├── requirements.txt
└── README.md
```

---

## 📊 Dataset Description

| Column | Type | Description |
|---|---|---|
| `student_id` | int | Unique student ID |
| `gender` | string | Male / Female |
| `age` | int | Student age (16–18) |
| `study_hours` | int | Daily study hours |
| `attendance` | int | Attendance percentage |
| `math_score` | int | Math exam score (0–100) |
| `science_score` | int | Science exam score (0–100) |
| `english_score` | int | English exam score (0–100) |
| `sports` | string | Participates in sports |
| `internet_access` | string | Has internet at home |
| `parent_education` | string | High School / Graduate / Postgraduate |
| `family_income` | string | Low / Medium / High |
| `final_grade` | string | **A / B / C / D** |

- **150 students**, 0 missing values, balanced grade distribution

---

## 📈 Visualizations

| Chart | Description |
|---|---|
| **EDA Dashboard** | 9-panel overview of all key variables |
| **Correlation Heatmap** | Pearson correlation between numeric features |
| **Score Distributions** | KDE + histogram for Math, Science, English |
| **Factor Relationships** | Scatter plots with trend lines by grade |
| **Grade Demographics** | Grade breakdown by gender & internet access |
| **Influencing Factors** | Top features correlated with average score |

---

## 💡 Key Insights

| # | Insight |
|---|---|
| 1 | **Study hours** is the strongest predictor of performance (r = 0.99) |
| 2 | Students studying **7+ hours/day** achieve Grade A consistently |
| 3 | Students with **postgraduate parents** score ~20 points higher |
| 4 | **Internet access** improves average score by ~15 points |
| 5 | **Attendance above 90%** strongly correlates with Grade A |
| 6 | **Female students** slightly outperform male students on average |
| 7 | **High-income families** show 25+ point advantage over low-income |
| 8 | Math, Science, English scores are highly correlated (r > 0.98) |

---

## 🔑 Top Influencing Factors

1. `study_hours` — Strongest driver of academic success
2. `attendance` — High attendance = high scores
3. `parent_education` — Educated parents support better outcomes
4. `family_income` — Resources affect performance
5. `internet_access` — Access to information matters

---

## 🚀 How to Run

```bash
# 1. Clone the repo
git clone https://github.com/<your-username>/eda-project.git
cd eda-project

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run EDA script
python eda_analysis.py

# 4. Or open Jupyter Notebook
jupyter notebook notebooks/EDA_Student_Performance.ipynb
```

---

## 🛠️ Technologies Used

| Tool | Purpose |
|---|---|
| **Python 3.10+** | Core language |
| **Pandas** | Data loading & statistical summaries |
| **NumPy** | Numerical computations |
| **Matplotlib** | Charts, dashboards, layouts |
| **Seaborn** | Statistical plots (boxplot, KDE, heatmap) |
| **Jupyter Notebook** | Interactive exploration |

---

*Submitted as part of the Data Engineering course — EDA Project.*
