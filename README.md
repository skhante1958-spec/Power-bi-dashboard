# 📊 Sales Analytics Dashboard | Power BI

## 🚀 Project Overview

This project is an end-to-end **Sales Analytics Dashboard** developed using **Microsoft Power BI** to analyze business performance across sales, customers, products, and geographical regions.

The primary objective of this project is to transform raw sales data into meaningful business insights through data cleaning, data transformation, data modelling, DAX calculations, and interactive visualizations.

The dashboard helps business stakeholders monitor key performance indicators (KPIs), identify sales trends, evaluate product performance, and make data-driven business decisions.

---

## 🛠️ Tools & Technologies

- **Power BI Desktop** – Dashboard development and data visualization
- **Power Query** – Data cleaning and transformation (ETL)
- **DAX (Data Analysis Expressions)** – Calculated measures and business KPIs
- **Data Modelling** – Star Schema architecture
- **Microsoft Excel / CSV** – Dataset management
- **GitHub** – Project documentation and version control

---

## 🔄 Project Workflow

The project follows a complete data analytics workflow:

1. **Data Collection** – Imported raw sales dataset into Power BI.
2. **Data Cleaning** – Identified and handled missing values, duplicate records, inconsistent formats, and incorrect data types.
3. **Data Transformation** – Used Power Query to transform and prepare data for analysis.
4. **Data Modelling** – Designed a Star Schema to establish relationships between fact and dimension tables.
5. **DAX Calculations** – Created measures to calculate sales, profit, quantity, orders, and other business KPIs.
6. **Data Visualization** – Developed interactive dashboards with charts, KPI cards, slicers, and filters.
7. **Business Insights** – Analyzed sales trends, customer behavior, product performance, and regional performance.

---

## 🧹 Data Cleaning & Transformation

Data cleaning was performed using **Power Query Editor**.

Key activities included:

- Handling missing and null values.
- Identifying and removing duplicate records where appropriate.
- Correcting data types.
- Standardizing date and text formats.
- Cleaning inconsistent categorical values.
- Checking data accuracy and consistency.
- Creating calculated columns where required.
- Preparing structured tables for data modelling.

---

## 🏗️ Data Modelling – Star Schema

A **Star Schema** data model was implemented to improve data organization, establish clear relationships, and support efficient analytical reporting.

The model consists of a central fact table connected to multiple dimension tables.

### Fact Table
- Fact_Sales

### Dimension Tables
- Dim_Customer
- Dim_Product
- Dim_Date
- Dim_Region

**Data Modelling Approach:**
- One-to-many relationships between dimension and fact tables.
- Primary and foreign key relationships.
- Centralized sales transaction data in the fact table.
- Descriptive attributes maintained in dimension tables.
- Optimized relationships for analytical queries.

### 📸 Data Model Diagram

<!-- Add your data model screenshot here -->

![Star Schema Data Model](images/data_model.png)

---

## 📐 DAX Measures & KPIs

DAX was used to create measures for evaluating business performance.

Some of the key KPIs include:

| KPI | Description |
|---|---|
| Total Sales | Overall revenue generated |
| Total Profit | Total profit earned |
| Total Orders | Number of orders received |
| Total Quantity | Total units sold |
| Total Customers | Unique customers |
| Average Order Value | Average revenue per order |
| Profit Margin | Profit as a percentage of sales |
| Year-over-Year Growth | Comparison of current and previous year sales |

Additional calculations can include time intelligence functions such as:
- TOTALYTD()
- SAMEPERIODLASTYEAR()
- DATEADD()
- DATESMTD()
- DATESQTD()

---

## 📊 Dashboard Overview

The dashboard provides an interactive view of business performance through different analytical perspectives.

### 1. Sales Performance Overview

<!-- Add your main dashboard screenshot here -->

![Sales Dashboard Overview](images/dashboard_overview.png)

Focus areas:
- Overall sales and profit performance.
- Total orders and quantity sold.
- Sales trends over time.
- Key business performance indicators.

### 2. Product Analysis

<!-- Add your product analysis screenshot here -->

![Product Analysis](images/product_analysis.png)

Focus areas:
- Best-performing products.
- Product category performance.
- Revenue contribution by product.
- Profitability analysis.

### 3. Customer Analysis

<!-- Add your customer analysis screenshot here -->

![Customer Analysis](images/customer_analysis.png)

Focus areas:
- Customer purchasing behavior.
- Customer contribution to revenue.
- Top customers by sales.
- Customer segmentation.

### 4. Regional Analysis

<!-- Add your regional analysis screenshot here -->

![Regional Analysis](images/regional_analysis.png)

Focus areas:
- Sales performance by region.
- Geographical sales distribution.
- Regional profitability.
- Identification of high-performing locations.

---

## 💡 Key Business Questions

The dashboard was designed to answer important business questions:

1. What is the overall sales and profit performance?
2. How are sales performing over time?
3. Which products generate the highest revenue?
4. Which product categories contribute the most to sales?
5. Which customers contribute the most to business revenue?
6. Which regions generate the highest sales?
7. What is the overall profit margin?
8. How does business performance change across different periods?
9. Which products or categories require improvement?
10. Where are the major opportunities for business growth?

---

## 📈 Business Value & Outcomes

This dashboard helps businesses:

- Monitor overall business performance.
- Identify revenue-generating products and categories.
- Understand customer purchasing patterns.
- Evaluate regional sales performance.
- Track profitability and business KPIs.
- Identify opportunities for improving sales.
- Support data-driven strategic decision-making.

---

## 📁 Repository Structure

```text
Sales-Analytics-PowerBI/
│
├── dataset/
│   └── sales_data.csv
│
├── dashboard/
│   └── sales_dashboard.pbix
│
├── images/
│   ├── dashboard_overview.png
│   ├── data_model.png
│   ├── product_analysis.png
│   ├── customer_analysis.png
│   └── regional_analysis.png
│
├── documentation/
│   ├── data_cleaning.md
│   ├── data_modeling.md
│   └── dax_measures.md
│
└── README.md
```

---

## ▶️ How to Use This Project

1. Clone or download this repository.
2. Navigate to the `dashboard` folder.
3. Download the `.pbix` file.
4. Open it using Microsoft Power BI Desktop.
5. Explore the dashboard using slicers, filters, and interactive visualizations.

**Note:** If the dataset is stored separately, update the data source path in Power BI before refreshing the report.

---

## 📌 Project Highlights

- End-to-end Power BI project.
- Real-world sales analytics scenario.
- Data cleaning and transformation using Power Query.
- Star Schema data modelling.
- Business KPI development using DAX.
- Interactive dashboard development.
- Business-focused analytical insights.

---

## 👨‍💻 Author

**Shivam Khante**

Aspiring Data Analyst | Business Intelligence Enthusiast

Interested in transforming raw data into actionable business insights using data analytics and visualization tools.

- GitHub: [Your GitHub Profile](https://github.com/YOUR-USERNAME)
- LinkedIn: [Your LinkedIn Profile](YOUR-LINKEDIN-URL)

---

⭐ If you find this project useful, feel free to star the repository!
