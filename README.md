# Customer Retention & Churn Analysis Dashboard

**Turning customer churn data into actionable retention strategies.**

**26.5% of customers churned, representing approximately $139K in monthly charges (30.5% of total monthly charges).** The analysis identifies month-to-month Fiber Optic customers as the highest-priority segment, accounting for **$100,482 in monthly charges — approximately 72% of the monthly charges associated with churned customers.**

## Dashboard Preview

![Customer Retention & Churn Analysis Dashboard](Dashboard_Preview.png)

*Interactive dashboard showcasing customer demographics, churn patterns, revenue impact, and retention insights.*

This project was developed as part of the Data Science & Analytics Internship — Future Interns (Task 2).

---

## Project Overview

Customer retention is an important driver of business growth and long-term profitability. Losing customers can directly affect recurring revenue and increase the need for customer acquisition.

This project analyzes the **Telco Customer Churn Dataset** to understand customer churn patterns, identify customer segments with higher churn rates, evaluate the financial impact of churn, and develop data-driven retention recommendations.

The analysis focuses on translating raw customer data into meaningful business insights that can help stakeholders prioritize retention efforts.

## Business Objectives

The analysis addresses the following business questions:

- Which customer segments experience the highest churn rates?
- Which customer characteristics and service factors are associated with churn?
- How much monthly revenue is represented by churned customers?
- Which customer segment should the business prioritize?
- What retention strategies could help reduce customer loss?

---

## Key Findings & Business Insights

The analysis revealed several customer groups with comparatively higher churn rates.

| Customer Segment | Churn Rate | Comparison |
|---|---:|---|
| Month-to-Month Contract | 42.7% | One-Year: 11.3%, Two-Year: 2.8% |
| First 12 Months of Tenure | 47.4% | After 12 Months: 17.1% |
| Fiber Optic Internet | 41.9% | DSL: 19.0% |
| Electronic Check Payment | 45.3% | Other Methods: 15.2%–19.1% |
| Senior Citizens | 41.7% | Other Customers: 23.6% |

### Key Observations

- Customers with month-to-month contracts show substantially higher churn than customers with longer-term contracts.
- Customers within their first year of subscription have a higher churn rate, highlighting the importance of early customer engagement.
- Fiber Optic customers experience higher churn compared with DSL customers.
- Electronic Check users represent a customer segment with comparatively high churn.
- Senior citizens show a higher churn rate than other customer groups.

These findings indicate associations within the dataset and should not be interpreted as proof of causation.

---

## Priority Customer Segment

### Month-to-Month + Fiber Optic Customers

The analysis identifies this combination as a high-priority segment for retention initiatives.

| Metric | Value |
|---|---:|
| Total Customers in Segment | 2,128 |
| Churned Customers | 1,162 |
| Segment Churn Rate | 54.6% |
| Monthly Charges Associated with Churned Customers | $100,482 |

**Business Interpretation:**

More than half of the customers in this segment have churned. Their associated monthly charges represent approximately 72% of the monthly charges associated with all churned customers.

This makes the segment a strong candidate for targeted retention campaigns.

---

## Revenue Impact

Customer churn represents a significant recurring revenue concern.

| Metric | Value |
|---|---:|
| Overall Customer Churn Rate | 26.5% |
| Monthly Charges Associated with Churned Customers | ~$139K |
| Share of Total Monthly Charges | 30.5% |
| Priority Segment's Monthly Charges | $100,482 |
| Priority Segment's Share of Churned Monthly Charges | ~72% |

The findings highlight the importance of identifying high-risk customer groups and prioritizing retention initiatives based on their potential revenue impact.

---

## Business Recommendations

Based on the observed churn patterns, the following actions are recommended:

| Finding | Recommended Action |
|---|---|
| High churn among month-to-month customers | Test discounted annual contract offers for eligible customers. |
| Higher churn during the first year | Introduce onboarding check-ins and early engagement programs. |
| Higher churn among Fiber Optic customers | Collect customer feedback to investigate pricing, service quality, and support concerns. |
| Higher churn among Electronic Check users | Test incentives for switching to automatic payment methods. |
| High revenue exposure in the priority segment | Prioritize targeted retention campaigns for month-to-month Fiber Optic customers. |

### Recommendation Validation

Retention strategies should be tested before large-scale implementation.

For example, offer a discounted annual contract to a small group of eligible month-to-month Fiber Optic customers and compare their churn outcomes with a similar group that does not receive the offer.

This helps evaluate whether the intervention actually improves retention.

---

## Dashboard Features

The interactive dashboard provides a consolidated view of customer behavior and business performance.

- Executive KPI Cards
- Customer Overview
- Customer Demographics Analysis
- Churn Rate Analysis
- Contract-Based Churn Analysis
- Internet Service Analysis
- Payment Method Analysis
- Revenue Impact Analysis
- Customer Retention Insights
- Business Recommendations
- Interactive Navigation Menu
- Dynamic Slicers and Filters

## Key Performance Indicators

The dashboard highlights important business metrics, including:

- Total Customers
- Churned Customers
- Customer Churn Rate
- Customer Retention Rate
- Total Monthly Charges
- Monthly Charges Associated with Churned Customers
- Customer Tenure Distribution
- Monthly Charges Analysis

---

## Tools & Technologies

- Microsoft Excel
- Power Query — Data Cleaning and Transformation
- PivotTables — Data Summarization and Analysis
- PivotCharts — Data Visualization
- VBA — Interactive Dashboard Navigation
- Dashboard Design and KPI Development

---

## Repository Structure

| File | Description |
|---|---|
| `Customer_Retention_Churn_Dashboard.xlsm` | Interactive dashboard workbook |
| `Dashboard_Preview.png` | Dashboard preview image |
| `Dashboard_Demo.mp4` | Dashboard walkthrough video |
| `Enable_Macros_Guide.jpeg` | Instructions for enabling VBA navigation |

## Dashboard Demonstration

[▶ Watch the Customer Retention & Churn Dashboard Demo](Dashboard_Demo.mp4)

---

## Dataset

**Dataset:** Telco Customer Churn — IBM Sample Dataset  
**Source:** Available through Kaggle  
**Records:** 7,043 customers

The dataset contains customer information across several categories:

- Customer Demographics
- Internet and Phone Services
- Contract Types
- Payment Methods
- Customer Tenure
- Monthly Charges
- Total Charges
- Churn Status

---

## How to Use the Dashboard

1. Download the Excel workbook from the repository.
2. Open `Customer_Retention_Churn_Dashboard.xlsm` in Microsoft Excel.
3. Enable macros if prompted and if you trust the file.
4. Use the navigation menu to explore the dashboard.
5. Apply slicers and filters to analyze different customer segments.

### Enabling VBA Navigation

The workbook uses VBA macros for interactive navigation.

If the navigation buttons do not work after downloading:

1. Right-click the downloaded `.xlsm` file.
2. Select **Properties**.
3. Check **Unblock**, if the option is available.
4. Click **Apply** and then **OK**.
5. Reopen the workbook.
6. Select **Enable Content** if prompted.

Only enable macros in files you trust.

---

## Analytical Limitations

This analysis is based on a snapshot of customer data.

It identifies patterns and associations between customer characteristics and churn, but it does not establish causation or show how churn changes over time.

The recommended retention strategies require further testing to measure their actual business impact.

---

## Skills Demonstrated

- Data Cleaning and Transformation
- Customer Churn Analysis
- Customer Retention Analysis
- Business Problem Solving
- KPI Development
- Data Visualization
- Interactive Dashboard Development
- Revenue Impact Analysis
- Business Insights and Recommendations
- Power Query
- PivotTables and PivotCharts
- VBA Automation

---

## Author

**Goli Akshaya**  
Aspiring Data Analyst

Interested in transforming data into meaningful business insights and supporting data-driven decision-making.

---

*Project Focus: Customer Analytics | Churn Analysis | Revenue Impact | Retention Strategy*
