# 📊 GST Revenue Reconciliation Analysis

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-11557c)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-4c72b0)](https://seaborn.pydata.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](https://opensource.org/licenses/MIT)

An **MBA Finance | Financial Data Analysis** project analyzing India's monthly Goods and Services Tax (GST) collections from **July 2017 to March 2026** (105 monthly observations) sourced from the GSTN Statistical Report.

This repository transforms raw monthly tax figures into structured financial insights through automated data quality audits, domestic vs. import revenue reconciliation, outlier screening, and visual dashboards designed to support finance decision-making.

---

## 🎯 Business Problem & Objectives

**Decision Owner:** Finance Manager  
**Core Objective:** Analyse monthly GST collections, reconcile tax components, and compare domestic vs. import revenue performance to support fiscal review and planning.

### Key Analysis Questions
1. How have monthly gross GST collections changed over time[cite: 10]?
2. Which financial year recorded the highest gross GST collection[cite: 10]?
3. How much collection came from domestic and import components[cite: 10]?
4. Which GST tax components (CGST, SGST, IGST, Comp Cess) contribute to the total collection[cite: 10]?
5. What data-quality limitations should be considered before reporting[cite: 10]?

---

## 📂 Dataset Overview

| Attribute | Details |
| :--- | :--- |
| **Source** | GSTN – 9 Years of GST Statistical Report (2017–2026) |
| **File Name** | `GST_Monthly_Collections_105_Rows_GSTN_Report.csv` |
| **Granularity** | One monthly observation per row |
| **Dimensions** | 105 rows × 18 columns |
| **Reporting Period** | July 2017 – March 2026 (9 Financial Years) |
| **Monetary Unit** | ₹ Crore |
| **Data Integrity** | 0 missing cells • 0 exact duplicates • 0 duplicate dates |[cite: 10]

> **Note on Reporting Period:** FY 2017–18 contains **9 months** (starting July 2017), whereas all subsequent financial years (2018–19 through 2025–26) contain full **12-month** reporting cycles[cite: 10].

---

## 📈 Key Financial Highlights

| Metric | Value (₹ Crore) |
| :--- | :---: |
| **Total Gross GST Collection (105 months)** | **₹14,131,771.0** |
| **Total Gross Domestic Collection** | **₹10,584,015.0** |
| **Total Gross Import Collection** | **₹3,547,756.1** |
| **Average Monthly Gross Collection** | **₹134,588.3** |
| **Median Monthly Gross Collection** | **₹131,526.0** |
| **Upper IQR Outlier Boundary** | **₹285,392.0** *(0 months flagged)* |[cite: 10]

### 🏆 Financial Year-wise Performance (FY 2017–18 to FY 2025–26)

| Financial Year | Months Reported | Gross GST Total (₹ Cr) | Avg. Monthly Gross (₹ Cr) |
| :---: | :---: | :---: | :---: |
| **2017–18** | 9 | 740,650.0 | 82,294.44 |
| **2018–19** | 12 | 1,177,370.0 | 98,114.17 |
| **2019–20** | 12 | 1,222,118.0 | 101,843.17 |
| **2020–21** | 12 | 1,136,800.0 | 94,733.33 |
| **2021–22** | 12 | 1,488,227.0 | 124,018.92 |
| **2022–23** | 12 | 1,807,679.0 | 150,639.92 |
| **2023–24** | 12 | 2,018,249.0 | 168,187.42 |
| **2024–25** | 12 | 2,208,860.0 | 184,071.67 |
| **2025–26** | 12 | **2,331,818.0** | **194,318.17** |[cite: 10]

---

## 🛠️ Project Workflow

1. **Step 01 — Business Problem Definition:** Outlining scope, decision owner, and core analytical questions[cite: 10].
2. **Step 02 — Data Source Documentation:** Recording dataset grain, reporting units (₹ Crore), and source metadata[cite: 10].
3. **Step 03 — Environment Setup & Data Ingestion:** Loading libraries (`pandas`, `numpy`, `matplotlib`, `seaborn`) and importing the CSV in Google Colab[cite: 10].
4. **Step 04 — Data Understanding:** Inspecting schema, numeric vs. categorical fields, and summary statistics[cite: 10].
5. **Step 05 — Data Quality Assessment:** Auditing missing values, genuine zero entries (`Cess_Domestic`: 1 recorded zero), duplicate rows/dates, and type validation[cite: 10].
6. **Step 06 — Data Cleaning & Preparation:** Standardizing datetime formats, numeric casting, and separating review records (0 flagged)[cite: 10].
7. **Step 07 — Descriptive Analysis & Aggregation:** Computing FY-wise totals, domestic vs. import splits, central tendencies, and IQR outlier boundaries[cite: 10].
8. **Step 08 — Data Visualization:** Generating publication-ready charts comparing fiscal-year trends and revenue components using both Matplotlib and Seaborn[cite: 10].

---

## 💻 Tech Stack

- **Language:** Python 3[cite: 10]
- **Data Manipulation:** Pandas, NumPy[cite: 10]
- **Data Visualization:** Matplotlib, Seaborn[cite: 10]
- **Environment:** Google Colab / Jupyter Notebook[cite: 10]

---

## 🚀 How to Run This Project

### Option 1: Google Colab (Recommended)
1. Download the `.ipynb` notebook from this repository.
2. Open [Google Colab](https://colab.research.google.com/) and upload the notebook.
3. Run the cells sequentially. When prompted in **Step 03**, upload `GST_Monthly_Collections_105_Rows_GSTN_Report.csv`[cite: 10].

### Option 2: Local Environment
```bash
# Clone the repository
git clone [https://github.com/](https://github.com/)<your-username>/gst-revenue-reconciliation-analysis.git
cd gst-revenue-reconciliation-analysis

# Install dependencies
pip install pandas numpy matplotlib seaborn jupyter

# Launch Jupyter Notebook
jupyter notebook
