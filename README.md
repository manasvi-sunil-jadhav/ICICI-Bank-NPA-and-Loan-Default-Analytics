# ICICI-Bank-NPA-and-Loan-Default-Analytics
# NPA and Loan Default Analytics: ICICI Bank

**A Financial Analytics Project | MSc Economics (Data Analytics)**

## Project Overview

This project examines the asset quality of ICICI Bank using quarterly financial data from June 2010 to June 2026. It analyses changes in Gross Non-Performing Assets (GNPA), Net Non-Performing Assets (NNPA), NPA additions, recoveries, provisioning and other financial indicators.

The study also explores whether selected financial indicators can provide early signals of deterioration in asset quality. Statistical analysis and predictive modelling are used to examine these relationships and evaluate their usefulness.

## Objectives

- Analyse the historical trends in GNPA and NNPA ratios.
- Examine NPA additions, recoveries, upgrades and write-offs.
- Study provisioning trends and the Provision Coverage Ratio (PCR).
- Identify financial indicators associated with subsequent changes in GNPA.
- Evaluate preliminary regression and classification models against simple baseline models.
- Develop recommendations for strengthening asset-quality monitoring.

## Dataset

| Particular | Details |
|---|---|
| Bank | ICICI Bank |
| Frequency | Quarterly |
| Study period | June 2010 – June 2026 |
| Observations | 65 |
| Monetary units | ₹ crore |
| Main variables | GNPA, NNPA, advances, NPA additions, recoveries, write-offs, provisions and PCR |

The dataset was compiled from ICICI Bank's quarterly financial disclosures and an existing financial-data workbook. The analysis distinguishes between reported and derived variables and documents data-quality and comparability concerns.

## Methodology

### 1. Data Preparation and Quality Checks
- Examined missing observations, duplicate dates and quarterly continuity.
- Checked calculations for derived variables.
- Reviewed NPA movement reconciliations.
- Identified changes in reporting definitions and data coverage.
- Distinguished directly reported values from derived estimates.

### 2. Exploratory and Financial Analysis
- Analysed quarterly GNPA and NNPA trends.
- Examined NPA additions, recoveries and write-offs.
- Studied provisioning trends and PCR.
- Calculated selected changes and financial ratios.
- Used descriptive statistics, correlation analysis and visualisations.

### 3. Early-Warning Indicator Analysis

Selected indicators, including net NPA additions relative to advances, advances growth, recoveries, write-offs and provisioning measures, were examined for their association with subsequent changes in GNPA.

Lagged regression and correlation analysis were used to screen potential indicators.

### 4. Predictive Model Evaluation

Linear regression and logistic regression were evaluated using a time-ordered training and test split. Their performance was compared with simple baseline models using appropriate evaluation metrics.

## Key Findings

- The GNPA ratio reached a reported peak of **9.90% in March 2018**, before declining to **1.42% in June 2026**.
- The NNPA ratio reached a reported peak of **5.43% in March 2017 and March 2018**, declining to **0.36% in June 2026**.
- Quarterly provisions and contingencies peaked at **₹7,083 crore in September 2016**.
- The annualised credit-cost proxy peaked at **6.27% in September 2016**.
- The analysis identified lagged net NPA additions relative to advances as a potential indicator for further investigation. The reported regression coefficient was 0.3104, with an R² of 0.186.

## Model Evaluation and Interpretation

The predictive modelling exercise did not establish a dependable forecasting model.

- Linear regression test MAE: **0.6733 percentage points**
- Training-mean baseline MAE: **0.0920 percentage points**

The regression model performed worse than the baseline. The classification exercise was also constrained by a very small test sample and should not be interpreted as evidence of reliable predictive performance.

These results highlight the importance of comparing analytical models with simple benchmarks rather than relying on model outputs alone.

## Limitations

- The analysis covers one bank and uses aggregate quarterly data.
- Historical reporting definitions and bases are not fully consistent.
- Some variables have limited coverage.
- Certain recovery observations are derived rather than independently reported.
- Some NPA movement observations do not reconcile fully.
- Borrower-level repayment histories, credit ratings and Special Mention Account (SMA) data are unavailable.
- The early-warning results are preliminary and do not establish causation or reliable out-of-sample prediction.

## Recommendations

- Monitor NPA additions alongside recoveries, upgrades and write-offs.
- Examine GNPA, NNPA, PCR and advances growth together rather than relying on one indicator.
- Maintain consistent reporting definitions and source documentation.
- Incorporate borrower-level and sector-level risk indicators where available.
- Validate early-warning models using larger samples and later, unseen observations.
- Compare predictive models against suitable baseline approaches before practical use.

## Tools and Techniques

**Tools:** R, Python

**Techniques:** Data cleaning, exploratory data analysis, financial ratio analysis, descriptive statistics, correlation analysis, lagged regression, linear regression, logistic regression and model evaluation.

**R packages used in the analysis:** ggplot2, lmtest, sandwich and zoo.

## Project Contributors

- Abhistha — 25060242004
- Gargi — 25060242046
- Manish — 25060242060
- Manasvi Jadhav — 25060242078

## Note

This project is an academic financial analytics study. Its findings are based on the available historical data and should not be treated as an operational credit-risk or borrower-default prediction system.
