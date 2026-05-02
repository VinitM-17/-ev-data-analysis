# ev-data-analysis
Exploratory data analysis and ML-style insights on 53 electric vehicles — filtering, outlier detection, correlation analysis, OOP recommendation engine, and hypothesis testing using Python &amp; Pandas.

# ⚡ Electric Vehicle (EV) Data Analysis

A complete data analysis project on a dataset of **53 electric vehicles** across 20 manufacturers. The project covers data cleaning, exploratory data analysis, outlier detection, correlation analysis, an OOP recommendation engine, and hypothesis testing — all in Python.

---

## 📁 Project Structure

```
ev-data-analysis/
├── EV_Analysis_Project.ipynb   # Main Jupyter Notebook
├── Python_-_FEV_dataset.xlsx   # Dataset
└── README.md
```

---

## 📊 Dataset

**Source:** FEV-data-Excel.xlsx  
**Size:** 53 rows × 25 features  
**Key columns:** Price (PLN), Engine power, Battery capacity, WLTP range, Energy consumption, Drive type, and more.

---

## 🔍 Tasks Covered

| Task | Description |
|------|-------------|
| **Task 1** | Filter EVs by budget (≤ 350K PLN) & range (≥ 400 km), group by manufacturer, calculate avg battery capacity |
| **Task 2** | Detect energy consumption outliers using the IQR method |
| **Task 3** | Visualise & quantify battery capacity vs. WLTP range correlation (Pearson r, R²) |
| **Task 4** | Build an `EVRecommender` OOP class — returns top-N EVs based on budget, range & battery criteria |
| **Task 5** | Two-sample Welch's t-test: Is Tesla's average engine power significantly different from Audi's? |

---

## 🛠️ Tech Stack

- **Python 3.x**
- `pandas` — data loading, filtering, grouping
- `numpy` — numerical operations
- `matplotlib` & `seaborn` — visualisations
- `scipy.stats` — hypothesis testing (`ttest_ind`)

---

## 🚀 Getting Started

```bash
# 1. Clone the repo
git clone https://github.com/your-username/ev-data-analysis.git
cd ev-data-analysis

# 2. Install dependencies
pip install pandas numpy matplotlib seaborn scipy openpyxl

# 3. Launch the notebook
jupyter notebook EV_Analysis_Project.ipynb
```

---

## 📈 Key Findings

- Battery capacity has a **strong positive correlation** with WLTP range (Pearson r ≈ 0.87)
- **AWD vehicles consume ~20–30% more energy** than 2WD variants
- The IQR method identified EVs with unusually high energy consumption — typically heavy performance SUVs
- Tesla and Audi show a **statistically significant difference** in average engine power

---

## 📄 License

This project is for educational purposes as part of the Internshala Python Training final project.
