# Real Estate Operations Delay Analysis

**Data Cleaning | Exploratory Data Analysis | Processing Time Analysis | Root Cause Analysis**

A data analytics internship project focused on analyzing real estate transaction processing times, identifying stages with longer processing durations, comparing operational performance, and generating business insights for a hypothetical property rental and resale agency.

---

## 1. Project Overview

This project focuses on Real Estate Operations Delay Analysis for a hypothetical property rental and resale agency.

The objective is to understand transaction processing times, identify stages that require more time, compare processing performance across cities and transaction types, and explore possible reasons for operational delays.

The project follows an end-to-end data analytics workflow, starting from synthetic dataset generation and data validation to exploratory data analysis, visualization, root cause hypotheses, and business recommendations.

**Project Details**

| Particular | Details |
|---|---|
| Project Name | Real Estate Operations Delay Analysis |
| Internship | Data Analytics Internship |
| Organization | MaMo TechnoLabs LLP |
| Domain | Real Estate |
| Dataset Type | Synthetic Data |
| Total Records | 10,000 |
| Original Columns | 12 |
| Final Columns | 18 |
| Analysis Tool | Python and Google Colab |

## 2. Project Objectives

- Generate a realistic real estate transaction dataset containing at least 10,000 records.
- Clean and validate the dataset.
- Calculate the time taken between different transaction stages.
- Analyze overall transaction processing time.
- Compare processing times across rental and resale transactions.
- Analyze city-wise, agent-wise, property-type-wise, and lead-source-wise performance.
- Identify stages with higher processing durations.
- Explore possible reasons for delays.
- Generate visualizations and business recommendations.

## 3. Tools and Technologies

| Tool / Library | Purpose |
|---|---|
| Python | Data analysis and processing |
| Google Colab | Interactive notebook environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |

## 4. Dataset Overview

The project uses a synthetic dataset containing 10,000 real estate transaction records.

The dataset includes information about transaction types, property types, cities, agents, lead sources, and transaction dates.

Six additional calculated columns were created to support processing-time analysis.

| Dataset Information | Details |
|---|---:|
| Total Records | 10,000 |
| Original Columns | 12 |
| Calculated Columns | 6 |
| Final Columns | 18 |
| Missing Values | 0 |
| Duplicate Records | 0 |
| Date Sequence Errors | 0 |

**Calculated Columns**

- `Inquiry_to_Viewing`
- `Viewing_to_Application`
- `Application_to_Agreement`
- `Agreement_to_Completion`
- `Total_Processing_Time`
- `Inquiry_Month`

**Note:** The dataset is synthetic and generated for educational and analytical purposes. It does not represent actual company or customer records.

## 5. Project Structure

```text
Real-Estate-Operations-Delay-Analysis/
│
├── Real_Estate_Operations_Delay_Analysis.ipynb
│
├── cleaned_real_estate_dataset.csv
│
├── EDA_Summary_Report.pdf
│
└── README.md
```

## 6. Analysis Workflow

The project follows these major analysis stages.

| Step | Analysis | Description |
|---|---|---|
| 01 | Dataset Generation | Generated 10,000 synthetic real estate transaction records. |
| 02 | Data Cleaning and Validation | Checked missing values, duplicate records, and date sequence errors. |
| 03 | Processing Time Calculation | Calculated the duration between transaction stages. |
| 04 | Exploratory Data Analysis | Examined transaction patterns and processing-time distributions. |
| 05 | Comparative Analysis | Compared processing times across transaction types, cities, agents, property types, and lead sources. |
| 06 | Root Cause Analysis | Identified stages requiring more time and explored possible reasons for delays. |
| 07 | Visual Summary | Presented important KPIs and analysis results through charts and visualizations. |

## 7. Key Findings and Business Insights

### 7.1 Overall Processing Time Analysis

- Average processing time: 44.92 days.
- Minimum processing time: 7 days.
- Maximum processing time: 84 days.
- Transactions above the overall average: 5,086 (50.86%).

**Insight:** The average transaction processing time is approximately 45 days. Transactions above the average can be reviewed to understand where additional time is being taken.

### 7.2 Stage-wise Processing Time Analysis

| Transaction Stage | Average Time |
|---|---:|
| Inquiry to Viewing | 7.51 days |
| Viewing to Application | 9.96 days |
| Application to Agreement | 12.53 days |
| Agreement to Completion | 14.93 days |

**Insight:** Agreement to Completion is the stage with the highest average processing time. It represents approximately 33.23% of the total average processing time across the four stages.

### 7.3 Transaction Type Analysis

| Transaction Type | Transactions | Average Processing Time |
|---|---:|---:|
| Rental | 5,013 | 44.89 days |
| Resale | 4,987 | 44.96 days |

**Insight:** Rental and resale transactions have nearly similar average processing times in the generated dataset.

### 7.4 City-wise Processing Time Comparison

| City | Average Processing Time |
|---|---:|
| Ahmedabad | 44.96 days |
| Surat | 44.56 days |
| Vadodara | 45.25 days |

**Insight:** Vadodara has the highest average processing time, while Surat has the lowest. However, the differences between the cities are relatively small.

### 7.5 Agent-wise Processing Time Analysis

| Agent | Average Processing Time |
|---|---:|
| Agent A | 44.62 days |
| Agent B | 45.06 days |
| Agent C | 45.11 days |

**Insight:** Agent A has the lowest average processing time among the three agents, while Agent C has the highest.

### 7.6 Lead Source Analysis

| Lead Source | Average Processing Time |
|---|---:|
| Referral | 45.07 days |
| Advertisement | 45.04 days |
| Social Media | 44.78 days |
| Website | 44.80 days |

**Insight:** Processing times are nearly similar across all four lead sources. Referral has the highest average, while Social Media has the lowest.

### 7.7 Monthly Processing Time Analysis

- January and April recorded the highest average processing time of 45.39 days.
- February recorded the lowest average processing time of 44.43 days.
- September recorded the highest transaction count with 894 transactions.
- February recorded the lowest transaction count with 748 transactions.

**Insight:** Monthly transaction volume and average processing time show some variation, but the differences in average processing time are relatively small.

### 7.8 Root Cause Analysis

The analysis identifies Agreement to Completion as the stage requiring the most time.

Possible reasons that may contribute to longer processing times include:

- Documentation and verification requirements.
- Agreement preparation and approval.
- Payment and completion formalities.
- Communication and coordination between parties.

**Note:** These are possible explanations, not confirmed causes. The generated dataset does not contain a specific reason-for-delay field.

## 8. Business Recommendations

Based on the analysis, the following recommendations can be considered:

1. **Agreement Completion:** Review the agreement-to-completion process to identify opportunities to reduce unnecessary waiting time.
2. **Documentation Management:** Maintain proper documentation and verification procedures.
3. **Transaction Monitoring:** Monitor transactions that take longer than the overall average processing time.
4. **City-wise Monitoring:** Review city-level processing performance and identify operational improvement opportunities.
5. **Agent Performance:** Monitor processing times across agents and share effective working practices.
6. **Monthly Performance:** Track monthly transaction volume and processing time to identify operational trends.
7. **Communication Improvement:** Improve coordination between agents, customers, and other parties involved in transactions.

## 9. Limitations

- The project uses synthetic data rather than actual real estate company records.
- The findings represent only the generated dataset.
- Above-average processing time does not automatically mean a transaction was delayed.
- Root cause explanations are hypotheses because the dataset does not include specific delay reasons.
- The analysis does not establish actual business performance or market conditions.

## 10. Final Outcome

This project demonstrates an end-to-end data analytics workflow involving:

- Synthetic dataset generation.
- Data cleaning and validation.
- Processing-time calculation.
- Exploratory Data Analysis.
- Transaction-stage analysis.
- City-wise and transaction-type comparisons.
- Agent-wise and lead-source analysis.
- Root cause hypotheses.
- Data visualization and business recommendations.

The project helped develop practical experience in Python-based data analysis, data visualization, processing-time analysis, and business-oriented analytical thinking.

---

**Developed as part of the Data Analytics Internship at MaMo TechnoLabs LLP.**

**Author: Sarthak Patel**
