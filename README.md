# Customer Segmentation Dashboard

## Project Overview
This project performs RFM (Recency, Frequency, Monetary) analysis on the Global Superstore dataset and visualizes customer segments in Power BI.

## Dataset
- **Source**: Kaggle — Global Superstore Sales Dataset
- **Size**: 51,290 rows × 27 columns
- **Period**: 2011 – 2015

## RFM Analysis

### What is RFM?
RFM is a customer segmentation technique based on three metrics:
- **R (Recency)**: How recently a customer made a purchase
- **F (Frequency)**: How often a customer makes purchases
- **M (Monetary)**: How much a customer spends

### Scoring Method
Each metric is scored 1–5 based on data distribution.

| Metric | Range | Scoring |
|---|---|---|
| Frequency | 29 – 108 | Higher = better |
| Monetary | 3,891 – 40,489 | Higher = better |
| Recency | 2013-11 – 2015-01 | More recent = better |

### Customer Segments

| Segment | Condition |
|---|---|
| VIP | F ≥ 4 and M ≥ 4 |
| Loyal Customer | F ≥ 3 and M ≥ 3 |
| High Value | F ≤ 2 and M ≥ 3 |
| Frequent Buyer | F ≥ 3 and M ≤ 2 |
| Regular Customer | All others |

## Process

**1. Data Transformation (Power Query)**
- Grouped by `Customer Name`
- Aggregated Frequency (order count), Monetary (sum of sales), Last Order (max date)
- Added F_Score, R_Score, M_Score columns
- Added RFM_Segment column

**2. Visualization (Power BI)**
- KPI Cards — Total Customers, VIP Count, At Risk Count
- Donut Chart — Customer distribution by segment
- Table — Customer-level RFM detail

## Key Insights
- Total customers: 795
- VIP customers: 29 (3.65%)
- Loyal customers account for the largest segment (39.87%)
- New customers make up 29.43%

## Tools Used
- Power BI Desktop — Visualization & DAX
- Power Query — Data transformation & RFM calculation

## File Structure
```
customer-segmentation-dashboard/
├── data/
│   └── Global_Superstore.csv
├── powerbi/
│   └── customer_segmentation.pbix
└── README.md
```
