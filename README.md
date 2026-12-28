# 🛒 E-Commerce Sales & Customer Analytics Solution

[![Power BI](https://img.shields.io/badge/Power%20BI-F2C94C?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![SQL](https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)

---

## 📌 Executive Summary

End-to-end analytics solution for evaluating sales performance, customer cohorts, and operational metrics in e-commerce, built on a practical stack:

* **Excel:** Initial raw data audit, deduplication, and hygiene checks.
* **T-SQL (SQL Server):** Business query logic, data filtering, conversion and cancellation calculations, and audience segmentation.
* **Power BI:** Semantic layer (DAX measures) and an interactive two-page dashboard with cross-filtering for visual storytelling.

---

## 📸 Visual Showcase

| 1. Executive Overview | 2. Industry Deep Dive |
| :---: | :---: |
| <img src="Screenshots/PART%201.png" width="400"> | <img src="Screenshots/PART%202%20-%20DEEP%20DIVE.png" width="400"> |

---

## ⚡ Analytical Logic & Governance Matrix

| Business Question | Solution (Stack) | Impact |
| :--- | :--- | :--- |
| **Revenue Inflation:**<br>How to avoid overstating revenue from canceled orders? | Filtered data in SQL and built a Power BI measure (`CALCULATE` by `delivered` status). | Eliminated a 74.2% revenue overstatement ($59.1M gross vs. $15.2M delivered). |
| **Cancellation Rate:**<br>How to accurately measure cancellations and returns? | Used exact division and metric calculations in Power BI (`DAX / SQL`). | Established a 24% overall cancellation baseline for logistics review. |
| **Marketing Budget:**<br>Which age group drives core revenue? | Segmented customers by age in Power BI (`age_group`). | Identified the 36–50 cohort ($19.5M revenue) as the primary targeting segment. |
| **Payment Efficiency:**<br>Which payment methods dominate transactions? | Aggregated payment share in SQL/Power BI (`GROUP BY payment_mode`). | Found UPI accounts for 32.71% of transactions and credit cards for 17.29%. |

---

## 💡 Strategic Action Plan

1. **Marketing Reallocation:** Focus primary ad spend on the **36–50 segment ($19.5M revenue driver)** and launch tailored loyalty programs.
2. **Checkout & Fee Optimization:** Make **UPI (32.71% of transactions)** the default option at checkout and negotiate lower acquiring fees with banks.
3. **Addressing 24% Cancellations:** Add a mandatory cancellation survey to capture root causes (logistics issues, slow delivery, or checkout friction).
4. **Metric Governance:** Standardize `delivered`-status filtering in SQL as the Single Source of Truth for finance to prevent budgeting errors.

---

## 🤖 AI Usage & Quality Control

* **Generation & Acceleration:** AI (Gemini) was used to speed up SQL query scaffolding (DDL, `CASE WHEN`) and DAX formulas.
* **Documentation & Formatting:** Assisted in structuring analytical documentation and README layout.
* **Quality Control:** All AI-generated scripts underwent manual validation and calculation testing in SSMS and Power BI.

---

## 📁 Repository Structure

```text
e-commerce-sales-customer-analytics/
├── Данные/               # Raw transactional dataset (E-Commerce Sales & Customer Analytics ORIGINAL.csv)
├── Power BI/
│   ├── DAX_MEASURES.docx
│   └── E-Commerce Sales & Customer Analytics Dashboard.pbix
├── Скриншоты/
│   ├── PART 1.png        # Part 1: Executive Overview & Demographics
│   ├── PART 2 - DEEP DIVE.png # Part 2: Operational Deep Dive
│   └── SCHEMA.png        # Model Architecture View
├── Sql/
│   └── E-Commerce Sales & Customer Analytics.sql # Suite of 9 T-SQL queries for ad-hoc analysis
├── .gitignore            # Excludes temporary PBIX / OS files
└── README.md             # Project documentation
