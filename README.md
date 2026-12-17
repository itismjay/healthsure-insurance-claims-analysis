# HealthSure Insurance Claims & Risk Analysis

## Project Overview

HealthSure Insurance Claims & Risk Analysis is a data analytics project focused on examining insurance claims, identifying patterns in claims flagged for potential fraud, and evaluating the financial exposure associated with those claims.

The project explores claim distribution, claim status, provider specialty risk, visit types, and financial exposure across insurance categories.

Using Microsoft Excel, Power BI and DAX, the project transforms raw claims data into meaningful insights that can support risk monitoring, financial oversight and better claims management decisions.

**Tools Used:** Microsoft Excel | Power BI | DAX

**Project Type:** Team Project  
**Tools Used:** Microsoft Excel | Power BI | DAX

## Business Problem

Insurance companies process large volumes of claims, making it important to identify unusual patterns, monitor financial exposure and understand where additional investigation may be necessary.

HealthSure Insurance needs to understand:

- What proportion of submitted claims are flagged for potential fraud?
- Which claim statuses account for the highest number of flagged claims?
- Which visit types have the highest flagged claim volumes?
- Which provider specialties have the highest flagged claim rates?
- How does the financial value of flagged claims vary across insurance categories?

The objective of this project is to analyse claims data and provide insights that can support better risk monitoring and claims management.

## Project Objectives

The analysis focuses on five areas:

1. **Claim Flag Distribution:** Determine the proportion of claims flagged for potential fraud.
2. **Claim Status Analysis:** Examine the distribution of flagged claims across approved, rejected and pending statuses.
3. **Visit Type Analysis:** Identify visit types with the highest flagged claim volumes.
4. **Provider Specialty Risk:** Compare flagged claim rates across provider specialties.
5. **Financial Exposure Analysis:** Examine the financial value of flagged claims across insurance categories.

## Dataset Overview

The dataset contains 10,000 insurance claim records, with information covering:

| Category | Relevant Fields |
|---|---|
| Claim Identification | Claim_ID, Provider_ID |
| Patient Information | Patient_Age, Patient_Gender |
| Medical Information | Diagnosis_Code, Procedure_Code, Chronic_Condition_Flag |
| Financial Information | Claim_Amount, Approved_Amount |
| Provider Information | Provider_Specialty, Patient_State |
| Claim Information | Claim_Status, Insurance_Type, Visit_Type |
| Submission Information | Claim_Submission_Date, Days_Between_Service_and_Claim |
| Risk Indicators | Is_Fraud, Number_of_Claims_Per_Provider_Monthly |

## Tools & Technologies

- **Microsoft Excel:** Data inspection, cleaning and preliminary exploration.
- **Microsoft Power BI:** Data modelling, dashboard development and data visualisation.
- **DAX:** Development of calculated measures and analytical KPIs.

  ## Team Contributions

This was a collaborative team project. My contributions included:

- Developing DAX measures to calculate key performance indicators and assess financial exposure.
- Contributing to the development and refinement of the Power BI dashboard including layout, colour theme, choice of charts
- Interpreting analytical findings

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Claims | 10,000 |
| Flagged Claims | 829 |
| Non-Flagged Claims | 9,171 |
| Fraud Flag Rate | 8.29% |
| Flagged Approved Amount | $452.53K |

## Key Findings & Insights

### 1. Claim Flag Distribution

Out of 10,000 claims analysed:

- 829 claims (8.29%) were flagged for potential fraud.
- 9,171 claims (91.71%) were not flagged.

This means approximately 8 out of every 100 claims in the dataset were flagged for further review.

### 2. Claim Status Analysis

The dashboard compares claim volumes and flagged claims across three statuses:

- Approved
- Rejected
- Pending

Rejected claims recorded the highest flagged claim count, followed by pending and approved claims.

This highlights the importance of monitoring flagged claims across different stages of the claims process, including claims that have already been approved.

### 3. Flagged Claims by Visit Type

The distribution of flagged claims across visit types was:

| Visit Type | Flagged Claims |
|---|---:|
| Emergency | 284 |
| Outpatient | 281 |
| Inpatient | 264 |
| **Total** | **829** |

Emergency visits recorded the highest number of flagged claims, closely followed by outpatient visits.

The relatively small difference between these categories suggests that flagged claims are distributed across all three visit types rather than being concentrated in only one.

### 4. Flagged Rate by Provider Specialty

Unlike a simple comparison of flagged claim counts, this analysis examines the percentage of claims flagged within each provider specialty.

| Provider Specialty | Flag Rate |
|---|---:|
| General Practice | 9.69% |
| Internal Medicine | 8.67% |
| Not Identified | 8.57% |
| Orthopedics | 8.54% |
| Pulmonology | 7.81% |
| Cardiology | 7.32% |
| Neurology | 6.99% |

**Key observations:**

- General Practice recorded the highest flag rate at 9.69%.
- Internal Medicine followed at 8.67%.
- Neurology recorded the lowest flag rate at 6.99%.
- The Not Identified category also recorded a relatively high flag rate of 8.57%, highlighting the importance of complete provider information.

General Practice and Internal Medicine may warrant closer monitoring based on their observed flag rates.

However, these percentages indicate flagged claim frequency, not confirmed fraud rates. Specialty-level claim volumes should also be considered when interpreting the results.

### 5. Flagged Claim Amount by Insurance Type

The financial exposure analysis compares the displayed flagged claim amounts across insurance categories.

| Insurance Type | Flagged Claim Amount |
|---|---:|
| Self-Pay | $113K |
| Medicare | $112K |
| Private | $111K |
| Medicaid | $105K |
| Not Identified | $12K |

**Key observations:**

- Self-Pay recorded the highest displayed flagged claim amount at approximately $113K.
- Medicare followed closely at $112K.
- Private insurance accounted for approximately $111K.
- Medicaid recorded approximately $105K.
- The Not Identified category accounted for approximately $12K.

The relatively small differences between Self-Pay, Medicare, Private and Medicaid suggest that flagged claim amounts are distributed across several insurance categories.

The figures are rounded dashboard values.

## Business Recommendations

Based on the findings, the following actions are recommended:

1. **Strengthen claims review:** Establish appropriate review procedures for claims flagged for potential fraud before making final fraud determinations.
2. **Monitor provider specialties:** Prioritise further investigation of General Practice and Internal Medicine based on their higher observed flag rates.
3. **Improve provider data quality:** Investigate missing or unidentified provider specialty information to improve reporting accuracy.
4. **Review visit type patterns:** Examine the factors contributing to the high flagged claim volumes across Emergency and Outpatient visits.
5. **Improve financial oversight:** Monitor flagged claim amounts across insurance categories and investigate differences between requested and approved amounts.
6. **Monitor approved flagged claims:** Review claims that have already been approved but were also flagged for potential fraud.

## Dashboard Preview

The Power BI dashboard provides an overview of:

- Total claims and flagged claim KPIs.
- Flagged claim distribution.
- Claim status comparison.
- Flagged claims by visit type.
- Flag rates by provider specialty.
- Flagged claim amounts by insurance type.

![HealthSure Insurance Claims Dashboard](screenshots/HealthSure-Dashboard.png)

## Project Limitations

- The dataset is simulated and may not fully represent real-world insurance claims behaviour.
- A fraud flag indicates a claim requiring further investigation; it does not confirm fraudulent activity.
- The analysis is primarily descriptive and does not establish causation.
- High flagged claim volumes do not necessarily indicate higher risk without considering total claim volumes.
- Financial exposure figures should not be interpreted as confirmed financial losses or savings.
- Displayed category amounts and chart labels are rounded, so they may not add up exactly to the headline KPI.

## Conclusion

This project demonstrates how data analytics and business intelligence tools can be used to examine insurance claims, identify potential risk patterns and assess financial exposure.

By combining descriptive analysis, DAX measures and Power BI visualisations, the project transforms raw claims data into business insights that can support claims monitoring, financial oversight and informed decision-making.

---

**Author:** Marvellous Jacob  
**Project:** HealthSure Insurance Claims & Risk Analysis  
**Project Type:** Team Project  
**My Role:** Data Analyst  
**Tools:** Microsoft Excel | Power BI | DAX
