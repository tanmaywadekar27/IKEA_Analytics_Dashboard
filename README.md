# IKEA Gifting – Customer Analytics & RFM Segmentation

An interactive customer analytics dashboard built using **Microsoft Power BI**, focused on customer behavior, revenue performance, retention analysis, and RFM-based customer segmentation.

---

## 📌 Project Overview

This project focuses on analyzing customer purchasing behavior for a fictional gifting retail business, IKEA Gifting. Using transactional retail data, the project explores revenue trends, customer retention, churn, and customer value.

The dashboard provides an interactive view of business performance and applies the **Recency, Frequency, and Monetary (RFM)** framework to segment customers based on their purchasing patterns.

The objective is to transform raw transactional data into meaningful business insights that can support customer relationship management, retention strategies, and data-driven decision-making.

## 🎯 Business Problem

Retail businesses need to understand how customers interact with their products and how purchasing behavior changes over time.

Without proper customer segmentation and retention analysis, businesses may struggle to:

- Identify their most valuable customers.
- Recognize customers who are becoming inactive.
- Understand revenue contribution across customer segments.
- Monitor customer churn and retention trends.
- Develop targeted strategies for different customer groups.

This project addresses these challenges through business performance analysis and RFM-based customer segmentation.

## ❓ Key Business Questions

1. How many customers are contributing to the business?
2. What is the overall revenue generated?
3. Which customer segments contribute the most revenue?
4. How is revenue distributed across customer segments?
5. How does customer churn change over time?
6. Which customers are most valuable based on their purchasing behavior?
7. Which customer groups require additional attention to improve retention?

## 📊 Key Performance Indicators

The dashboard tracks the following key metrics:

| KPI | Dashboard Value |
|---|---:|
| Total Customers | 5,881 |
| Total Revenue | ~$17.37M |
| Churned Percentage | ~51% |
| Average Customer Value | ~$2.95K |

*Values are based on the dashboard's displayed results and may change when filters are applied.*

## 📂 Dataset

**Dataset:** Online Retail II  
**Source:** UCI Machine Learning Repository

The dataset contains 1,067,371 transaction records from a UK-based online retail business, covering the period from December 2009 to December 2011.

It includes transaction-level information such as:

- Invoice Number
- Stock Code
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

**Dataset Link:** https://archive.ics.uci.edu/dataset/502/online+retail+ii

## ⚙️ Project Workflow

The project follows the workflow demonstrated in the project guide:

### 1. Data Preparation and Cleaning

- Imported the Online Retail II transactional dataset.
- Prepared the data for customer-level analysis.
- Addressed missing and inconsistent data.
- Handled duplicate transaction records.
- Processed date-related information for time-based analysis.
- Prepared relevant fields for revenue and customer calculations.

### 2. Data Analysis

- Examined transaction and customer purchasing patterns.
- Analyzed revenue performance.
- Prepared customer-level metrics.
- Explored customer behavior over time.

### 3. RFM Analysis

RFM analysis is used to evaluate customers using three dimensions:

| Metric | Description |
|---|---|
| Recency | How recently a customer made a purchase |
| Frequency | How frequently a customer makes purchases |
| Monetary | How much revenue a customer generates |

Customers are scored using the RFM framework and grouped into meaningful segments based on their purchasing behavior.

### 4. Customer Segmentation

The project uses six customer segments:

| Segment | Description |
|---|---|
| Champions | Highly valuable and active customers |
| Loyal | Customers with consistent purchasing behavior |
| At Risk | Customers who may become inactive |
| Lost | Customers with low recent engagement |
| New | Recently acquired customers |
| Needs Attention | Customers requiring further engagement |

### 5. Dashboard Development

The prepared customer and business metrics are presented through an interactive Power BI dashboard using KPI cards, charts, tables, slicers, and navigation controls.

## 📈 Dashboard Structure

The Power BI report contains two pages.

### 1. Business Overview

Provides a high-level view of business performance.

**Key Components:**
- Total Customers
- Total Revenue
- Churned Percentage
- Average Customer Value
- Total Revenue by Segment
- Revenue Retention by Segment
- Total Revenue by Month, Quarter, and Year

**Interactive Filters:**
- Month
- Quarter
- Year
- Country
- Segment
- IsChurned

### 2. RFM Analysis

Focuses on customer segmentation and customer-level performance.

**Key Components:**
- Customer Segmentation Matrix
- Total Customers by Segment
- Total Revenue by Segment
- Average Recency Score
- Average Frequency Score
- Average Monetary Score
- Average Customer Value by Segment
- Churned Percentage by Month, Quarter, and Year

**Interactive Features:**
- Segment and Country toggle buttons
- Customer segmentation matrix
- Time-based analysis

## 🔍 Key Insights

- The dashboard analyzes **5,881 customers** and approximately **$17.37 million** in total revenue.
- The displayed churned percentage is approximately **51%**, highlighting the importance of customer retention analysis.
- Champions represent a high-value customer group, with 1,291 customers contributing approximately $11.86 million in revenue.
- The Loyal segment contains 1,416 customers.
- RFM segmentation helps distinguish high-value customers from customers who may require additional engagement.

## 🎨 Power BI Theme

The dashboard uses a custom IKEA-inspired Power BI JSON theme.

**Theme characteristics:**
- Blue and yellow color palette.
- Clean and minimal dashboard styling.
- Consistent visual formatting.
- Clear KPI and chart presentation.

The theme is inspired by IKEA's visual identity and is used for educational and portfolio purposes.

## 🛠️ Tools and Technologies

| Tool / Technology | Purpose |
|---|---|
| Microsoft Power BI | Dashboard development and visualization |
| Power Query | Data preparation and transformation |
| DAX | Measures and analytical calculations |
| SQL Server / SSMS | Database preparation, following the project guide |
| Python | Data analysis and preprocessing, following the project guide |
| RFM Analysis | Customer scoring and segmentation |
| JSON | Custom Power BI theme |

## 📚 Concepts Applied

- Business Intelligence
- Exploratory Data Analysis
- Data Cleaning and Transformation
- Customer Analytics
- Revenue Analysis
- Customer Retention
- Churn Analysis
- RFM Analysis
- Customer Segmentation
- Data Visualization
- DAX Measures
- Interactive Dashboard Design

## 🚀 How to Use

1. Clone or download this repository.
2. Open the `.pbix` file using Microsoft Power BI Desktop.
3. Refresh the data if the dataset connection requires it.
4. Navigate between the Business Overview and RFM Analysis pages.
5. Use the available slicers and interactive controls to explore the dashboard.

## 🔮 Future Improvements

- Develop a customer churn prediction model.
- Add customer lifetime value analysis.
- Introduce customer cohort analysis.
- Build more detailed customer retention reports.
- Add automated data refresh capabilities.

## ⚠️ Disclaimer

IKEA Gifting is a fictional business concept created for educational and portfolio purposes. This project is not affiliated with, endorsed by, or officially associated with IKEA.

The dashboard uses an IKEA-inspired visual theme for demonstration purposes.

## 👨‍💻 Author

**Tanmay Wadekar**

- GitHub: https://github.com/tanmaywadekar27
- LinkedIn: https://linkedin.com/in/tanmay-wadekar

---

If you find this project useful, feel free to explore the repository and share your feedback.
