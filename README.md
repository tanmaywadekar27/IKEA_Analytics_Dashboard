# IKEA Gifting – Customer Analytics & RFM Segmentation

A customer analytics project built in **Microsoft Power BI** to explore purchasing patterns, track business performance, and understand customer value using RFM segmentation.

The idea behind this project was to take retail transaction data and turn it into a dashboard that makes it easier to understand who the customers are, how much they contribute to revenue, and which groups may need more attention.

---

## 📌 About the Project

IKEA Gifting is a fictional retail business used as the basis for this project. I worked with the Online Retail II dataset to explore customer purchasing behavior and build an interactive report around business performance and customer retention.

Rather than looking at sales figures alone, the project also uses **Recency, Frequency, and Monetary (RFM) analysis** to group customers according to their buying habits.

The main goal was to bring these different aspects together in Power BI so that business performance and customer behavior could be explored in one place.

---

## 📸 Dashboard Preview

### Business Overview

![Business Overview](Screenshots/Business_Overview.png)

### RFM Analysis

![RFM Analysis](Screenshots/RFM_Analysis.png)

---

## 🎯 What I Wanted to Understand

For a retail business, knowing the total revenue is useful, but it doesn't tell the whole story. It is also important to know which customers generate that revenue, how recently they purchased, and whether they are likely to return.

Some of the questions I focused on were:

- How many customers have purchased from the business?
- What is the total revenue generated?
- Which customer segments contribute the most to revenue?
- How is revenue distributed across different segments?
- How does churn change over time?
- Which customers are the most valuable?
- Which customer groups might need attention to improve retention?

The dashboard was designed to make these questions easier to investigate through interactive visuals and filters.

---

## 📊 Key Metrics

These are the overall figures displayed in the dashboard:

| Metric | Value |
|---|---:|
| Total Customers | 5,881 |
| Total Revenue | ~$17.37M |
| Churned Percentage | ~51% |
| Average Customer Value | ~$2.95K |

*These figures reflect the displayed dashboard results. Selecting different filters can change the values.*

---

## 📂 Dataset

**Dataset:** Online Retail II  
**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

The dataset contains approximately 1.07 million transaction records from a UK-based online retailer, covering December 2009 to December 2011.

It includes information such as:

- Invoice Number
- Stock Code
- Product Description
- Quantity
- Invoice Date
- Unit Price
- Customer ID
- Country

This transaction-level data provides the foundation for studying sales trends and identifying customer purchasing patterns.

---

## ⚙️ Project Approach

I followed the general workflow demonstrated in the project guide and organized the analysis into the following stages.

### 1. Data Preparation

The first step was getting the transaction data ready for analysis.

The preparation process covered:

- Importing the Online Retail II dataset.
- Checking missing and inconsistent values.
- Handling duplicate records.
- Working with invoice dates for time-based analysis.
- Preparing the relevant fields for revenue and customer calculations.

### 2. Exploring Customer and Revenue Data

Once the data was prepared, the focus shifted to understanding the business.

This included looking at customer purchasing patterns, revenue contribution, and changes in business performance over time.

### 3. RFM Analysis

RFM is the main customer analysis technique used in this project. It evaluates customers using three measures:

| Metric | What it tells us |
|---|---|
| Recency | How recently a customer made a purchase |
| Frequency | How often a customer makes purchases |
| Monetary | How much a customer spends |

These measures help distinguish customers who purchase regularly from those who have not interacted with the business recently.

### 4. Customer Segmentation

Based on the RFM approach, customers are grouped into six segments:

| Segment | Interpretation |
|---|---|
| Champions | Highly valuable and recently active customers |
| Loyal | Customers with consistent purchasing behavior |
| At Risk | Previously valuable customers who may be becoming inactive |
| Lost | Customers with low recent engagement |
| New | Recently acquired customers |
| Needs Attention | Customers who may benefit from additional engagement |

This makes it easier to understand the customer base instead of treating every customer in the same way.

### 5. Building the Power BI Report

The final stage was bringing the analysis together in Power BI.

I used KPI cards, charts, tables, slicers, and toggle buttons to make the report interactive and allow users to explore the results from different perspectives.

---

## 📈 Dashboard Pages

The report contains two pages, each focusing on a different part of the analysis.

### 1. Business Overview

This page gives a quick picture of the business's overall performance.

**What it includes:**

- Total Customers
- Total Revenue
- Churned Percentage
- Average Customer Value
- Total Revenue by Segment
- Revenue Retention by Segment
- Revenue trends by Month, Quarter, and Year

**Available filters:**

- Month
- Quarter
- Year
- Country
- Segment
- IsChurned

These filters make it possible to narrow down the results and see how different customer groups or time periods affect business performance.

### 2. RFM Analysis

This page takes a closer look at customer segments and their contribution to the business.

**What it includes:**

- Customer segmentation matrix
- Total Customers by Segment
- Total Revenue by Segment
- Average Recency Score
- Average Frequency Score
- Average Monetary Score
- Average Customer Value by Segment
- Churned Percentage trends by Month, Quarter, and Year

It also includes **Segment and Country toggle buttons**, allowing the analysis to be viewed from different perspectives.

---

## 🔍 Some Observations

A few interesting points stood out while exploring the dashboard:

- The analysis covers **5,881 customers**, with total revenue of approximately **$17.37 million**.
- The displayed churned percentage is around **51%**, making customer retention an important area to investigate.
- The **Champions** segment contains 1,291 customers and contributes approximately **$11.86 million** in revenue.
- The **Loyal** segment contains 1,416 customers.
- The RFM breakdown makes it easier to identify high-value customers and distinguish them from groups that may need more attention.

These figures provide a starting point for understanding the customer base. The interactive report allows further exploration using the available filters.

---

## 🎨 Power BI Theme

I created a custom JSON theme for the report, using an IKEA-inspired blue and yellow colour palette.

The intention was to keep the dashboard clean and consistent while giving it a visual identity that fits the fictional business.

Some of the theme elements include:

- Blue and yellow as the primary colours.
- Consistent formatting across visuals.
- A minimal layout.
- Clear presentation of KPIs and charts.

---

## 🛠️ Tools and Technologies

| Tool / Technology | How it was used |
|---|---|
| Microsoft Power BI | Dashboard creation and visualization |
| Power Query | Data preparation and transformation |
| DAX | Measures and calculations |
| SQL Server / SSMS | Database preparation, following the project guide |
| Python | Data analysis and preprocessing, following the project guide |
| RFM Analysis | Customer scoring and segmentation |
| JSON | Custom Power BI theme |

---

## 📚 Concepts Covered

- Business Intelligence
- Data Cleaning and Transformation
- Exploratory Data Analysis
- Customer Analytics
- Revenue Analysis
- Customer Retention
- Churn Analysis
- RFM Analysis
- Customer Segmentation
- DAX Calculations
- Interactive Data Visualization

---

## 🚀 How to Explore the Project

1. Clone or download this repository.
2. Open the `.pbix` file in Microsoft Power BI Desktop.
3. Refresh the data if required by the dataset connection.
4. Open the **Business Overview** page to explore overall performance.
5. Switch to **RFM Analysis** to explore customer segments.
6. Try the slicers and toggle buttons to see how the results change.

---

## 🔮 Possible Improvements

There are a few directions in which this project could be extended:

- Build a machine learning model to predict customer churn.
- Add customer lifetime value analysis.
- Explore customer purchasing patterns using cohort analysis.
- Develop more detailed customer retention reports.
- Set up automated data refresh.

---

## ⚠️ Disclaimer

IKEA Gifting is a fictional business concept created for educational and portfolio purposes. This project is not affiliated with, endorsed by, or officially associated with IKEA.

The dashboard uses an IKEA-inspired visual theme for demonstration purposes only.

---

## 👨‍💻 Author

**Tanmay Wadekar**

- GitHub: [tanmaywadekar27](https://github.com/tanmaywadekar27)
- LinkedIn: [Tanmay Wadekar](https://linkedin.com/in/tanmay-wadekar)

---

If you have any feedback or suggestions, feel free to share them!
