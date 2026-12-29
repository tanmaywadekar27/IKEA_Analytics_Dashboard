# IKEA Gifting – Customer Analytics and RFM Segmentation

A customer analytics project built using Microsoft Power BI. The report analyzes retail transactions, revenue trends, customer retention and customer segments using RFM analysis.

## Project Overview

IKEA Gifting is a fictional retail business used for this project. The analysis is based on the Online Retail II dataset, which contains transaction records from a UK-based online retailer.

The project focuses on business performance and customer purchasing behavior. It uses revenue analysis, customer metrics and Recency, Frequency and Monetary (RFM) segmentation to examine the customer base.

The final Power BI report contains two pages: Business Overview and RFM Analysis.

## Dashboard Preview

### Business Overview

![Business Overview](Screenshots/Business_Overview.png)

### RFM Analysis

![RFM Analysis](Screenshots/RFM_Analysis.png)

## Dataset

**Dataset:** Online Retail II  
**Source:** UCI Machine Learning Repository

[Download Online Retail II Dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

The dataset contains approximately 1.07 million transaction records covering December 2009 to December 2011.

The main fields used in the analysis include:

| Column | Description |
|---|---|
| Invoice Number | Transaction identifier |
| Stock Code | Product identifier |
| Description | Product description |
| Quantity | Number of units purchased |
| Invoice Date | Date and time of transaction |
| Unit Price | Price per unit |
| Customer ID | Customer identifier |
| Country | Customer's country |

## Project Workflow

The project follows the workflow covered in the reference guide.

### 1. Data Preparation

The transaction data is prepared for customer and revenue analysis. The preparation process covers missing values, duplicate records, date fields and the data required for revenue calculations.

### 2. Data Analysis

The prepared data is used to examine purchasing patterns, customer activity and revenue performance.

The analysis includes customer-level calculations and time-based revenue analysis.

### 3. RFM Analysis

RFM analysis evaluates customers using three measures:

| Measure | Meaning |
|---|---|
| Recency | How recently a customer made a purchase |
| Frequency | How often a customer makes purchases |
| Monetary | How much a customer spends |

Customers are scored using these measures and assigned to segments based on their purchasing behavior.

### 4. Customer Segmentation

The report uses six customer segments:

| Segment | Description |
|---|---|
| Champions | High-value customers with recent purchasing activity |
| Loyal | Customers with consistent purchasing behavior |
| At Risk | Customers who may be becoming inactive |
| Lost | Customers with low recent engagement |
| New | Recently acquired customers |
| Needs Attention | Customers who may require further engagement |

### 5. Power BI Report

The prepared data and calculated metrics are presented in an interactive Power BI report using KPI cards, charts, a customer segmentation matrix, slicers and toggle buttons.

## Dashboard Pages

### 1. Business Overview

This page provides an overview of customer and revenue performance.

**KPIs**
- Total Customers
- Total Revenue
- Churned Percentage
- Average Customer Value

**Visuals**
- Total Revenue by Segment
- Revenue Retention by Segment
- Total Revenue by Month, Quarter and Year

**Slicers**
- Month
- Quarter
- Year
- Country
- Segment
- IsChurned

### 2. RFM Analysis

This page focuses on customer segmentation and the performance of individual segments.

**Visuals and metrics**
- Customer segmentation matrix
- Total Customers by Segment
- Total Revenue by Segment
- Average Recency Score
- Average Frequency Score
- Average Monetary Score
- Average Customer Value by Segment
- Churned Percentage by Month, Quarter and Year

The page also includes Segment and Country toggle buttons for changing the perspective of the analysis.

## Key Results

The following values are displayed in the report:

| Metric | Value |
|---|---:|
| Total Customers | 5,881 |
| Total Revenue | Approximately $17.37M |
| Churned Percentage | Approximately 51% |
| Average Customer Value | Approximately $2.95K |
| Champions | 1,291 customers |
| Champions Revenue | Approximately $11.86M |
| Loyal | 1,416 customers |

These values represent the displayed results before applying additional filters. They can change depending on the selections made in the report.

## Power BI Theme

The report uses a custom JSON theme with an IKEA-inspired blue and yellow colour palette. The theme maintains consistent colours and formatting across the dashboard visuals.

## Tools and Technologies

| Technology | Purpose |
|---|---|
| Microsoft Power BI | Report development and visualization |
| Power Query | Data preparation and transformation |
| DAX | Measures and analytical calculations |
| SQL Server / SSMS | Database preparation, following the reference workflow |
| Python | Data analysis and preprocessing, following the reference workflow |
| RFM Analysis | Customer scoring and segmentation |
| JSON | Power BI theme configuration |

## Repository Structure

```text
IKEA-Gifting/
│
├── README.md
├── IKEA_Dashboard.pbix
│
└── Screenshots/
    ├── Business_Overview.png
    └── RFM_Analysis.png
```

## How to Open the Report

1. Clone or download this repository.
2. Open `IKEA_Dashboard.pbix` using Microsoft Power BI Desktop.
3. If prompted, update the data source location to match your local dataset.
4. Refresh the data if required.
5. Navigate between Business Overview and RFM Analysis.
6. Use the slicers and toggle buttons to explore the report.

The original dataset is available from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii).

## Future Improvements

- Add customer lifetime value analysis.
- Include customer cohort analysis.
- Develop a customer churn prediction model.
- Expand customer retention analysis.
- Automate the data refresh process.

## Disclaimer

IKEA Gifting is a fictional business concept created for educational and portfolio purposes. This project is not affiliated with or endorsed by IKEA. The dashboard uses an IKEA-inspired visual theme for demonstration purposes.

## Author

**Tanmay Wadekar**

- GitHub: [tanmaywadekar27](https://github.com/tanmaywadekar27)
- LinkedIn: [Tanmay Wadekar](https://linkedin.com/in/tanmay-wadekar)
