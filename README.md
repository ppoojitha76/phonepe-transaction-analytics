# 📊 PhonePe Pulse Digital Payment Analysis Dashboard

## 1. 📌 Project Overview

This project analyzes PhonePe digital payment data to understand transaction performance, transaction value, user growth, app engagement, transaction behavior, and geographical performance.

An interactive Power BI dashboard was developed to transform raw digital payment data into meaningful business insights.

The dashboard provides an overall business view and allows users to perform detailed analysis using Year and State slicers.

The project focuses on transaction trends, user activity, app engagement, transaction type contribution, geographical performance, and growth analysis.

---

## 2. 🎯 Business Objective

The main objective of this project is to analyze digital payment performance and identify important business trends.

The analysis focuses on:

- Total transaction amount
- Total transaction volume
- Average transaction amount
- Registered users
- App opens
- Transaction type contribution
- State wise transaction performance
- Quarterly transaction trends
- Registered user growth
- App engagement trends
- Growth across different periods
- Year wise performance
- State wise performance

The dashboard helps understand transaction behavior, identify high performing states, evaluate user engagement, and compare business performance across different periods.

---

## 3. 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Power BI | Dashboard development and data visualization |
| DAX | KPI calculations and business logic |
| Power Query | Data cleaning and transformation |
| SQL | Data querying and analysis |
| CSV | Source datasets |

---

## 4. 📂 Dataset

The project uses three datasets containing digital payment transaction, user, and geographical information.

The datasets are stored in the `dataset` folder.

## 5. 🧹 Data Preparation

Power Query was used to clean and transform the datasets before building the Power BI dashboard.

### Data Cleaning Steps

- Checked missing values
- Checked duplicate records
- Corrected data types
- Cleaned state information
- Prepared Year fields
- Prepared Quarter fields
- Validated transaction values
- Prepared registered user data
- Prepared app engagement data
- Standardized relevant fields
- Created relationships between datasets
- Validated calculated metrics

The transformed data was then loaded into the Power BI data model.

---

## 6. 📊 KPI Cards

The dashboard contains five KPI cards that provide a quick overview of digital payment performance.

### 💰 Total Amount

Shows the total monetary value of digital payment transactions.

**Overall Value:** ₹121.41T

**Growth:** ↑ 631.0%

---

### 🔢 Total Transactions

Shows the total number of digital payment transactions.

**Overall Value:** 72B

**Growth:** ↑ 580.1%

---

### 👥 Registered Users

Shows the total registered user base.

**Overall Value:** 85M

**Growth:** ↑ 615.1%

---

### 📱 App Opens

Shows application engagement through the number of app opens.

**Overall Value:** 555M

**Growth:** ↑ 608.6%

---

### 💵 Average Amount

Shows the average monetary value per transaction.

**Overall Value:** ₹1.69K

**Growth:** ↑ 7.5%

---

## 7. 📈 Dashboard Visualizations

The dashboard contains five major visualizations.

### 7.1 Transaction Volume and Value by Quarter

**Visual:** Combination Chart

This chart compares transaction volume and transaction value across the four quarters.

**Business Purpose:**

Helps identify periods with higher transaction activity and transaction value.

**Key Insight:**

Q4 recorded the highest transaction volume and transaction value.

---

### 7.2 Registered Users Growth by Quarter

**Visual:** Column Chart

This chart shows registered user activity across quarters.

**Business Purpose:**

Helps understand how the registered user base changes over time.

**Observed Values:**

- Q4: approximately 22M
- Q3: approximately 22M
- Q2: approximately 21M
- Q1: approximately 20M

---

### 7.3 App Engagement Trend by Quarter

**Visual:** Area Chart

This chart shows app opens across quarters.

**Business Purpose:**

Helps understand changes in application engagement over time.

**Key Insight:**

The displayed analysis shows the highest app engagement in Q3, followed by Q4, Q1, and Q2.

---

### 7.4 Top 10 States by Transaction Value

**Visual:** Horizontal Bar Chart

This chart ranks the top 10 states according to transaction value.

**Top Performing State:**

Telangana

**Displayed Transaction Value:** ₹16.5T

Other high performing states include:

- Maharashtra
- Karnataka
- Andhra Pradesh
- Rajasthan
- Uttar Pradesh
- Madhya Pradesh
- Bihar
- Delhi
- West Bengal

**Business Purpose:**

Identifies the geographical markets contributing the highest transaction value.

---

### 7.5 Transaction Value by Transaction Type

**Visual:** Donut Chart

This chart shows the contribution of different transaction types to total transaction value.

### Transaction Type Contribution

**Peer to peer payments**

₹99.27T

80.11%

**Merchant payments**

₹19.23T

15.84%

**Recharge**

₹4.75T

3.91%

**Business Purpose:**

Identifies which transaction categories contribute the largest share of transaction value.

**Key Insight:**

Peer to peer payments contribute the largest share of total transaction value.

---

## 8. 🎛️ Interactive Slicers

The dashboard contains two interactive slicers.

### Year Slicer

The Year slicer allows users to select a specific year.

When a year is selected:

- KPI cards update
- Transaction values update
- Transaction volumes update
- Registered user metrics update
- App engagement metrics update
- Average transaction amount updates
- State analysis updates

This allows users to perform year wise analysis.

---

### State Slicer

The State slicer allows users to select a specific state.

When a state is selected, the dashboard provides a focused view of that geographical market.

This allows users to analyze:

- Transaction amount
- Transaction volume
- Average transaction amount
- Registered users
- App opens
- Transaction type contribution
- Quarterly performance

---

## 10. 💡 Key Business Insights

- **Q4 Performance:** Q4 recorded the highest transaction volume and transaction value.
- **Transaction Type:** Peer to peer payments dominate overall transaction value.
- **Top State:** Telangana records the highest transaction value overall.
- **Registered Users:** The dashboard records approximately 85M registered users.
- **App Engagement:** The dashboard records approximately 555M total app opens.
- **Transaction Value:** Overall transaction value reaches approximately ₹121.41T.
- **Transaction Volume:** Overall transaction volume reaches approximately 72B transactions.
- **Average Amount:** Average transaction value is approximately ₹1.69K.
- **User Growth:** Registered users show 615.1% growth compared with previous period.
- **App Growth:** App opens show 608.6% growth compared with previous period.

---

## 11. 📸 Dashboard Screenshots

### Dashboard Overview

The complete dashboard provides an overall view of transaction performance, users, app engagement, transaction types, state wise performance, and key business insights.

![PhonePe Dashboard Overview](screenshots/phonepe_dashboard_overview.png)

### Year Filter Analysis

The dashboard was filtered using the Year slicer.

**Selected Year:** 2020

The KPI cards and connected visualizations update based on the selected year.

![PhonePe Year Filter Analysis](screenshots/phonepe_year_filter_analysis.png)

### State Filter Analysis

The dashboard was filtered using the State slicer.

**Selected State:** Andhra Pradesh

The dashboard updates to provide a focused view of the selected state.

![PhonePe State Filter Analysis](screenshots/phonepe_state_filter_analysis.png)

---

## 12. ❓ Business Questions Answered

1. What is the total transaction amount?
2. What is the total transaction volume?
3. What is the average transaction amount?
4. Which quarter has the highest transaction activity?
5. Which quarter has the highest transaction value?
6. Which transaction type contributes the most transaction value?
7. What percentage of transaction value comes from peer to peer payments?
8. Which states generate the highest transaction value?
9. What are the top 10 states by transaction value?
10. How does the registered user base change by quarter?
11. How does app engagement change by quarter?
12. How does transaction performance change by year?
13. How does transaction performance change by state?
14. How does average transaction amount change after filtering?
15. How do KPI values change when a year is selected?
16. How do KPI values change when a state is selected?
17. Which periods show stronger transaction performance?
18. Which geographical markets show stronger transaction performance?
19. Which transaction types contribute the largest share of transaction value?
20. How does user growth change across periods?
21. How does app engagement change across periods?

---

## 13. 🎓 Skills Demonstrated

### Data Analysis

- Data Cleaning
- Data Transformation
- Business Analysis
- Transaction Analysis
- User Analysis
- Trend Analysis
- Geographical Analysis
- Comparative Analysis

### Power BI

- Dashboard Development
- Data Modeling
- KPI Cards
- Combination Charts
- Horizontal Bar Charts
- Column Charts
- Donut Charts
- Area Charts
- Interactive Slicers
- Filter Based Analysis

### DAX

- Aggregation Measures
- Total Calculations
- Average Calculations
- Growth Calculations
- Period Comparison
- KPI Development
- Dynamic Calculations

### Power Query

- Data Cleaning
- Data Transformation
- Data Type Management
- Data Preparation
- Data Validation

### SQL

- Data Querying
- Aggregation
- Filtering
- Grouping
- Business Analysis

### Data Visualization

- KPI Cards
- Combination Charts
- Horizontal Bar Charts
- Column Charts
- Donut Charts
- Area Charts
- Interactive Filters

---

## 14. 🚀 Project Outcome

This project transforms raw digital payment data into an interactive Power BI business intelligence dashboard.

The final dashboard provides a consolidated view of:

- Total transaction amount
- Total transaction volume
- Registered users
- App opens
- Average transaction amount
- Transaction value by transaction type
- Top 10 states by transaction value
- Quarterly transaction performance
- Registered user growth
- App engagement trends
- Growth metrics
- Year wise analysis
- State wise analysis

The interactive Year and State slicers allow users to move from an overall business view to a focused analysis of a specific year or state.

The project demonstrates the complete analytical workflow from data preparation and transformation to data modeling, DAX calculations, visualization, interactive filtering, and business insight generation.

---

# 📁 Repository Structure

```text
PhonePe-Digital-Payment-Analysis/
│
├── README.md
│
├── dataset/
│   ├── dataset_1.csv
│   ├── dataset_2.csv
│   └── dataset_3.csv
│
├── screenshots/
│   ├── phonepe_dashboard_overview.png
│   ├── phonepe_year_filter_analysis.png
│   └── phonepe_state_filter_analysis.png
│
└── Digital Payment Analysis Dashboard.pbix
