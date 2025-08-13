# Python Fundamentals — Data Cleaning & Transformation using Pandas

![Made with Python](https://img.shields.io/badge/Python-Pandas-blue)
![Data Wrangling](https://img.shields.io/badge/Focus-Data%20Wrangling-informational)

## 📌 Project Overview
This project involves cleaning, transforming, and integrating **three different datasets** — Employee, Seniority Level, and Project — into a single analysis-ready DataFrame using **Pandas** and **NumPy**.  
The work was completed as part of the Python Fundamentals Capstone project, covering end-to-end **data wrangling** tasks from missing value handling to business rule-based data updates.

---

## 🎯 Objectives
- Read three separate CSV datasets and create DataFrames
- Handle missing values in project cost using a running average
- Split, merge, and join data for integration
- Apply business rules for bonus, promotion, and demotion
- Aggregate project costs per employee
- Filter data based on text patterns

---

## 🗂 Dataset Description
**Employee DataFrame**
- `ID` — Project head ID
- `Name` — Full name
- `Gender`, `City`, `Age`

**Seniority Level DataFrame**
- `ID`
- `Designation Level` — 1 (highest) to 4 (lowest)

**Project DataFrame**
- `ID`
- `Project`
- `Cost`
- `Status`

---

## 📜 Tasks Implemented
1. **Create CSV files** for the 3 datasets.
2. **Handle missing values** in `Project Cost` using running average (`for` loop).
3. **Split `Name`** into `First Name` and `Last Name`.
4. **Join** all three datasets into `Final` DataFrame.
5. Add **Bonus column** (5% of project cost for finished projects).
6. **Demote designation level** for failed projects; remove level > 4.
7. Add **Mr./Mrs.** prefix; drop `Gender`.
8. **Promote** level by 1 for employees older than 29.
9. **Aggregate** project costs per employee → `TotalProjCost` DataFrame.
10. **Filter** employees whose city contains letter `o`.

---

## 🛠️ Technologies Used
- **Python 3**
- **Pandas** — DataFrame operations, merging, aggregations
- **NumPy** — Array-based calculations
- **Jupyter Notebook** — Code & outputs in one place

---

## ▶️ How to Run
```bash
# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Open the notebook
jupyter notebook notebooks/data_cleaning.ipynb
