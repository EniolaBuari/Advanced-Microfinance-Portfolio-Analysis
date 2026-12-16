# Advanced Microfinance Loan Portfolio Risk & Performance Analysis

## Project Overview

This project presents an advanced end-to-end financial performance and credit risk analysis of Crestline Microfinance Bank, a fictional Nigerian microfinance institution.

The project leverages Microsoft Power BI, Power Query and advanced DAX to transform complex financial and operational datasets into actionable management insights.

The primary objective is to evaluate loan portfolio health, identify emerging credit risks, assess operational performance and support data-driven decision-making.

## Executive Dashboard

![Executive Overview](Exec%20Overview.png)

## Business Objectives

- Monitor loan disbursement and repayment performance.
- Evaluate portfolio quality using Portfolio at Risk (PAR30).
- Identify early credit risk deterioration through vintage analysis.
- Analyse delinquency migration and loan recovery patterns.
- Assess branch and loan officer performance.
- Identify portfolio concentration risks.
- Develop actionable business recommendations.

## Tools and Technologies

- Microsoft Power BI Desktop
- Microsoft Excel
- Power Query
- Data Analysis Expressions (DAX)
- Relational Data Modelling
- Interactive Data Visualisation

## Dataset Overview

The project uses a synthetic microfinance dataset designed to simulate realistic lending and repayment operations.

| Dataset | Records |
|---|---:|
| Customers | 3,000 |
| Loans | 3,500 |
| Installment Schedule | 43,755 |
| Repayment Transactions | 39,548 |
| Portfolio Snapshots | 42,000 |
| Collections Actions | 1,059 |
| Loan Products | 6 |
| Branches | 10 |
| Loan Officers | 40 |
| **Total Records** | **132,908** |

**Portfolio snapshot reporting period:** November 2025 – October 2026.

**Closing portfolio reporting date:** 31 October 2026.

## Project Methodology

### 1. Data Preparation and Cleaning

- Imported multiple Excel datasets into Power BI.
- Corrected data types and standardised date formats.
- Checked duplicate records and missing values.
- Performed referential integrity checks.
- Identified and excluded invalid pre-disbursement observations from relevant analyses.

### 2. Data Modelling

- Established relationships between fact and dimension tables.
- Created a dedicated date dimension.
- Configured active and inactive date relationships.
- Implemented appropriate relationship cardinality and filter direction.

![Power BI Data Model](model%20view.png)

### 3. Advanced DAX Calculations

Developed measures and calculated columns covering:

- Loan disbursement and principal repayment.
- Interest collection and principal recovery rate.
- Outstanding loan portfolio.
- Portfolio at Risk (PAR30).
- Monthly portfolio growth.
- Vintage and cohort performance.
- Months on Book.
- Delinquency transition rates.
- Cure and roll rates.
- Branch and loan officer rankings.
- Portfolio concentration.
- Herfindahl-Hirschman Index (HHI).

### 4. Dashboard Development

Designed eight interactive dashboard pages with consistent corporate branding, KPI cards, conditional formatting, slicers, tooltips and page navigation.

## Dashboard Pages

### Page 1 — Executive Overview

Provides a consolidated view of financial performance, portfolio quality and key credit risk indicators.

![Executive Overview](Exec%20Overview.png)

### Page 2 — Portfolio Trends

Evaluates monthly disbursements, principal repayments, outstanding portfolio balances and interest collection.

![Portfolio Trends](Portfolio%20trends.png)

### Page 3 — Vintage and Cohort Analysis

Tracks credit risk performance across loan origination cohorts using Months on Book and historical PAR30 ratios.

![Vintage Analysis](Vintage.png)

### Page 4 — Delinquency Migration Analysis

Analyses movements between delinquency categories, risk deterioration, improvement, cure rates and current-to-delinquent roll rates.

![Delinquency Migration](Delinq.png)

### Page 5 — Portfolio Segmentation

Evaluates portfolio exposure and credit risk across loan products, borrower segments and origination credit ratings.

![Portfolio Segmentation](port%20seg.png)

### Page 6 — Branch Performance

Compares branch productivity, loan recovery, outstanding exposure and portfolio quality.

![Branch Performance](branch.png)

### Page 7 — Loan Officer Performance

Assesses loan officer productivity, recovery performance, credit risk and performance rankings.

![Loan Officer Performance](loan%20officer.png)

### Page 8 — Risk Concentration Analysis

Evaluates borrower, product, branch, sector and collateral concentration risks.

![Risk Concentration](risk%20conc.png)

## Key Performance Indicators

| Performance Indicator | Result |
|---|---:|
| Cumulative Loan Disbursement | ₦1.68 Billion |
| Total Loans Disbursed | 3,500 |
| Principal Recovery Rate | 92.38% |
| Interest Collected | ₦242.52 Million |
| Closing Outstanding Portfolio | ₦128.03 Million |
| Active Loans | 811 |
| PAR30 Exposure | ₦18.58 Million |
| PAR30 Ratio | 14.52% |
| Monthly Portfolio Growth | -21.14% |
| Delinquency Deterioration Rate | 8.41% |
| Delinquency Improvement Rate | 7.19% |
| Cure Rate | 47.32% |
| Current-to-Delinquent Roll Rate | 6.31% |
| Top 10 Borrower Concentration | 9.85% |
| Top 3 Product Concentration | 54.60% |
| Top 3 Branch Concentration | 37.34% |
| Product Concentration Index (HHI) | 1,689 |

## Key Findings

### Financial Performance

- Approximately ₦1.68 billion in cumulative loan disbursements across 3,500 loans.
- Cumulative principal recovery rate of 92.38%.
- Monthly outstanding portfolio contraction of 21.14%.

### Portfolio Quality

- PAR30 exposure of ₦18.58 million represents 14.52% of outstanding principal.
- The April 2026 loan cohort recorded a peak observed PAR30 ratio of 24.42%.
- Delinquency deterioration exceeded improvement by 1.22 percentage points.

### Branch and Loan Officer Performance

- Ibadan and Lokoja recorded the highest observed branch PAR30 ratios.
- Yaba and Ikeja demonstrated comparatively stronger portfolio quality.
- Loan officer productivity and portfolio quality varied across the institution.
- High disbursement volumes did not necessarily translate into strong portfolio quality.

### Risk Concentration

- Loans without collateral accounted for 36.64% of outstanding exposure and recorded a PAR30 ratio of 18.17%.
- The three largest loan products accounted for 54.60% of outstanding exposure.
- The ten largest borrowers accounted for 9.85% of outstanding exposure.
- Product HHI of 1,689 indicates relatively balanced outstanding exposure across the six loan products.

## Business Recommendations

| Identified Concern | Recommended Action |
|---|---|
| Elevated PAR30 | Strengthen targeted loan recovery strategies. |
| High-risk loan cohorts | Introduce cohort-based early-warning indicators. |
| Branch portfolio deterioration | Conduct targeted reviews of high-risk branches. |
| Product-specific credit risk | Review product underwriting criteria. |
| Unsecured lending risk | Strengthen borrower affordability assessments. |
| Loan officer performance gaps | Implement balanced performance assessments and targeted training. |
| Portfolio concentration | Establish internal exposure monitoring thresholds. |
| Portfolio contraction | Investigate declining loan origination and portfolio balances. |

## Management Insights Report

The detailed management report provides executive insights, analytical findings and prioritised business recommendations across the eight dashboard pages.

[View Management Insights Report](Management_Insights.pdf)

## Data Validation and Quality Assurance

The project incorporated:

- Data integrity and duplicate checks.
- Referential integrity validation.
- Financial reconciliation.
- PAR30 calculation consistency checks.
- Reporting date validation.
- Vintage and delinquency migration validation.
- Branch and loan officer ranking checks.
- Slicer and navigation testing.

## Project Files

This repository contains:

- Synthetic Excel dataset.
- Interactive Power BI PBIX file.
- Eight dashboard screenshots.
- Power BI data model screenshot.
- Management insights and recommendations PDF.
- Project documentation.

To explore the interactive dashboard, download the PBIX file from this repository and open it using Microsoft Power BI Desktop.

## Skills Demonstrated

- Financial Data Analysis
- Credit Risk Analysis
- Advanced DAX
- Power Query
- Data Cleaning and Transformation
- Relational Data Modelling
- Time Intelligence
- Financial Reconciliation
- Vintage and Cohort Analysis
- Delinquency Migration Analysis
- Portfolio Segmentation
- Concentration Risk Analysis
- Dashboard Design
- Business Intelligence Reporting
- Management Recommendations

## Conclusion

This project demonstrates how advanced business intelligence techniques can support microfinance institutions in monitoring portfolio performance, identifying credit risks and improving operational decision-making.

The interactive dashboard provides a comprehensive framework for evaluating financial performance while balancing loan portfolio growth, recovery performance and credit risk management.

## Disclaimer

Crestline Microfinance Bank is a fictional institution. All datasets and financial results used in this project are synthetic and intended solely for educational and professional portfolio purposes.

The findings do not represent the actual performance of any financial institution.

## Author

**Eniola Abimbola-Buari**

Data Analyst | Financial Data Analysis | Excel | SQL | Power BI
