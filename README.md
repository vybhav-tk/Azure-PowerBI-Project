# Nursing Home Staffing Analysis (Azure + Power BI)

This project analyzes U.S. nursing home data to identify facilities that may be understaffed relative to their resident population and care needs, and converts that insight into actionable staffing recommendations. 

It combines domain knowledge (healthcare + CMS standards) with modern data engineering (Azure Medallion Architecture) and business intelligence (Power BI dashboards).

---

## Problem Statement

The project answers this core question:

> **Which nursing homes do not have sufficient nursing staff for their residents, and how can we quantify and prioritize those shortages?**

Using publicly available data from the Centers for Medicare & Medicaid Services (CMS), we:
* Identify understaffed facilities
* Measure the severity of staffing shortages
* Convert gaps into real staffing hours needed per day
* Prioritize facilities using risk indicators (ratings, inspections, turnover)

---

## Dataset

* **Source:** CMS Provider Data Catalog
* **Link:** [Nursing Home Provider Data](https://data.cms.gov/provider-data/dataset/4pq5-n9py#data-table)

We use two primary datasets:

1. **Provider-Level Data**
   * One row per nursing home facility.
   * Includes staffing hours (RN, LPN, Nurse Aide hours per resident per day).
   * Facility size (beds, residents).
   * Ratings (Overall, Staffing, Inspection, Quality).
   * Turnover, penalties, and deficiencies.
2. **State & National Benchmarks**
   * Aggregated averages used for comparative analysis.

---

## Key Concepts (Simplified)

* **HPRD (Hours Per Resident Day):** A staffing intensity metric. 
  * *Example:* `0.5 RN HPRD = 0.5 RN hours per resident per day`
* **Staff Types:**
  * **RN:** Registered Nurse (clinical oversight)
  * **LPN:** Licensed Practical Nurse
  * **Aide:** Hands-on daily care
* **Understaffing (Defined as):**
  * Below CMS baseline thresholds **OR** * Below expected levels after adjusting for resident complexity (case-mix).

> **Actionable Metric:** > `Staffing Gap (HPRD) × Avg Residents = Missing Hours per Day`

---

## Architecture Overview

This project follows the **Medallion Architecture** in Azure:
`Raw Data ➔ Bronze ➔ Silver ➔ Gold ➔ Power BI`

### Azure Components Used
* **Azure Data Lake Storage Gen2 (ADLS)**
* **Azure Data Factory (ADF)**
* **Data Flows** (for transformations)
* **Power BI** (for visualization)

---

## ETL Pipeline (End-to-End)

### Bronze Layer (Raw Ingestion)
* **Source:** CSV files from CMS.
* Stored in ADLS without modification (schema preserved exactly).

### Silver Layer (Cleaned & Standardized)
Key transformations include:
* Data type corrections.
* Handling missing/invalid values.
* Renaming columns for usability.
* Filtering irrelevant fields.
* Creating structured tables: *Facility Info, Staffing Metrics, Quality Indicators*.

### Gold Layer (Business Logic & KPIs)
Derived metrics include:

**Staffing Metrics**
* `Total Nurse HPRD`
* `RN Ratio = RN HPRD / Total HPRD`

**Staffing Gaps**
* `RN Gap = Target RN HPRD − Actual RN HPRD`
* `Total Gap = Target Total HPRD − Actual Total HPRD`

**Operational Metrics**
* Hours Needed per Day
* Weekend vs. Weekday Staffing Difference
* Turnover Risk Indicators

> **Example Calculation:**
> * `RN Gap` = 0.55 - 0.40 = 0.15
> * `Residents` = 100
> * **Result:** 15 RN hours needed per day.

---

## Power BI Dashboard

The dashboard is designed for operations managers and decision-makers to easily digest complex data.

### Pages & Insights

#### Executive Overview
* **KPIs:** Avg Staffing Levels, % Understaffed Facilities, Total Staffing Gap, Geographic distribution.
* **Answers:** *Where is the problem overall?*

#### Operational Analysis
* Staffing Mix (RN vs. LPN vs. Aide), Weekend vs. Weekday Staffing, Staffing Gaps by facility/state.
* **Answers:** *Where exactly is staffing breaking down?*

#### Risk & Quality Analysis
* Staffing vs. Ratings, Deficiencies & penalties, Turnover trends.
* **Answers:** *Which understaffed facilities are most risky?*

#### Workforce Stability
* RN turnover, Staff churn, Admin turnover.
* **Answers:** *Are staffing issues structural or temporary?*

---

## Business Value

This project transforms raw public data into decision intelligence:
* **Identify** critical staffing shortages.
* **Quantify** real workforce gaps.
* **Highlight** high-risk facilities.
* **Support** staffing allocation decisions.

---

## Key Takeaways

* Staffing must be evaluated relative to residents, not in isolation.
* RN shortages are the most critical risk factor.
* Weekend staffing often reveals hidden issues.
* Combining staffing + quality + turnover = a true view of risk.

---

## Tech Stack

* Azure Data Factory
* Azure Data Lake Storage Gen2
* Power BI
* CSV (CMS Open Data)

---

## Future Improvements

- [ ] Predictive modeling (staffing risk forecasting).
- [ ] Time-series trend analysis.
- [ ] Integration with real-time staffing systems.
- [ ] Optimization models for staff allocation.

---

## 👤 Author

This project was built as an end-to-end data engineering + analytics solution combining:
**Healthcare Domain Understanding** • **Azure Data Pipelines** • **Business Intelligence Storytelling**
