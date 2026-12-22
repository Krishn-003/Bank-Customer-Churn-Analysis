# Bank Customer Churn Analysis | Power BI

## Project Overview

This is a self-initiated data analytics project focused on understanding customer churn in the banking sector using Microsoft Power BI.

The project analyzes customer information to identify churn patterns across geographical regions, age groups, and other customer segments. An interactive single-page dashboard was developed to present key metrics, highlight important patterns, and communicate insights that could support customer retention analysis.

## Business Problem

Customer churn is an important business concern for banks because losing existing customers can affect revenue, customer relationships, and long-term business growth.

Using the available customer dataset, I explored the following business questions:

- What proportion of customers have exited the bank?
- How many customers are currently active?
- Does customer churn vary across geographical regions?
- Which age groups show comparatively higher churn?
- What customer characteristics are associated with customer exits?

Since this was a self-initiated project, the analytical questions and project scope were independently defined after reviewing the dataset.

## Project Objectives

- Analyze customer churn and retention patterns.
- Compare churn across geographical regions.
- Identify customer segments with comparatively higher churn.
- Examine the relationship between customer demographics and churn.
- Develop an interactive dashboard to communicate findings and support business analysis.

## Dataset

- **Dataset:** Bank Customer Churn Dataset
- **Records:** 10,000 customer records
- **Domain:** Banking
- **Key attributes:** Customer demographics, geography, account balance, credit score, tenure, number of products, and customer status.

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and data visualization |
| Power Query | Data cleaning and transformation |
| DAX | Calculated measures and KPI development |
| Excel | Dataset handling |

## Dashboard Overview

The project features an interactive single-page Power BI dashboard designed to provide a consolidated view of customer churn.

The dashboard includes:

- Key performance indicators for customer analysis.
- Customer churn and retention metrics.
- Geographical churn comparison.
- Age-group analysis.
- Customer segmentation and demographic analysis.
- Interactive slicers for exploring different customer segments.

## Key Performance Indicators

The dashboard focuses on the following metrics:

- Total Customers
- Exited Customers
- Active Customers
- Customer Churn Rate
- Average Customer Tenure

## Key Insights

The analysis highlighted the following observations:

1. **Geographical Analysis:** Germany showed a comparatively higher customer churn rate than France and Spain. This identifies Germany as a region worth investigating further, rather than establishing geography as the cause of churn.

2. **Age-Group Analysis:** Customers in the 45–64 age range showed comparatively higher churn in the analysis. This segment may require further investigation to understand its retention patterns.

3. **Customer Retention:** Comparing active and exited customers provides a clearer understanding of customer attrition and helps identify segments that may need additional attention.

## Business Recommendations

Based on the observed patterns, the following actions could be considered by a bank:

- Investigate the factors contributing to comparatively higher churn in Germany.
- Examine customer needs and service experiences among the 45–64 age group.
- Monitor churn metrics regularly to identify changes in customer retention.
- Use customer segmentation to develop more targeted retention strategies.
- Conduct further analysis using customer feedback and service-related data to understand the reasons behind customer exits.

These are suggested actions based on the analysis, not proven causes of customer churn.

## Project Approach

As this was a self-initiated project, I independently defined the analytical scope and objectives.

The project was completed through the following steps:

1. Reviewed the dataset and explored the available customer attributes.
2. Identified customer churn as the primary business problem.
3. Defined analytical questions and selected relevant KPIs.
4. Cleaned and transformed the dataset using Power Query.
5. Created calculated measures using DAX.
6. Developed an interactive single-page dashboard in Power BI.
7. Analyzed customer segments and summarized the findings into business recommendations.

## Limitations

- The analysis is based only on the information available in the dataset.
- The dataset does not provide confirmed reasons for why customers exited.
- The observed patterns indicate associations and should not be interpreted as proof of causation.
- Additional customer feedback, service history, and transaction-related information would help investigate the reasons behind churn more deeply.

## Repository Structure

```text
Bank-Customer-Churn-Analysis/
│
├── Dashboard/
│   ├── Bank_Customer_Churn_Analysis.pbix
│   └── Screenshots/
│       ├── README.md
│       └── Bank_Customer_Churn_Dashboard.png
│
└── README.md
```

## Conclusion

This project demonstrates how Power BI, Power Query, and DAX can be used to transform customer data into meaningful business insights.

Through an interactive dashboard, the analysis highlights customer churn patterns across different segments and geographical regions, providing a foundation for further investigation and data-driven customer retention strategies.

---

**Project Type:** Data Analytics | Business Intelligence  
**Tools:** Microsoft Power BI, DAX, Power Query, Excel
