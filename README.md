# 📊 Retail Revenue & Customer Intelligence

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-purple)
![Status](https://img.shields.io/badge/Project-Completed-success)
![Internship](https://img.shields.io/badge/CodeAlpha-Data%20Analytics-orange)

## 📌 Project Overview

Retail Revenue & Customer Intelligence is a Data Analytics project developed as part of the **CodeAlpha Data Analytics Internship**.

This project analyzes the UCI Online Retail dataset to understand revenue performance, product sales, customer purchasing behavior, and business trends.

The goal is to transform raw transactional data into meaningful insights that support data-driven business decisions.

## 🎯 Objectives

- Analyze overall retail revenue and sales performance.
- Identify top-performing products and countries.
- Analyze customer purchasing frequency.
- Perform RFM-based customer segmentation.
- Investigate cancellations and their financial impact.
- Discover trends and patterns using Exploratory Data Analysis (EDA).
- Provide actionable business recommendations.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Data analysis |
| Pandas | Data cleaning and manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |
| Excel | Dataset format |

## 📂 Project Structure

```text
CodeAlpha_Retail_Revenue_Customer_Intelligence/
│
├── data/
│   ├── raw/
│   │   └── Online Retail.xlsx
│   └── processed/
│       └── cleaned_retail_sales.csv
│
├── notebooks/
│   └── 01_Retail_Revenue_Customer_Intelligence.ipynb
│
├── src/
│
├── reports/
│   ├── outputs/
│   │   ├── monthly_revenue.csv
│   │   ├── top_products_by_revenue.csv
│   │   ├── country_revenue.csv
│   │   ├── customer_segment_summary.csv
│   │   ├── purchase_frequency_summary.csv
│   │   ├── final_kpi_summary.csv
│   │   └── business_insights.csv
│   │
│   └── Retail_Revenue_Customer_Intelligence_Report.md
│
├── tests/
│
├── dashboard/
│
└── README.md
```

## 📈 Key Performance Indicators

| Metric | Result |
|---|---:|
| Total Revenue | £10,642,110.80 |
| Total Orders | 19,960 |
| Average Order Value | £533.17 |
| Unique Customers | 4,338 |
| Top Revenue Country | United Kingdom |
| Top Revenue Product | DOTCOM POSTAGE |
| Highest Revenue Customer Segment | Champions |
| Cancellation Impact | −£893,979.73 |

## 🔍 Analysis Performed

### 1. Data Cleaning
- Removed duplicate records.
- Prepared data for analysis.
- Created a Revenue column.
- Filtered valid completed sales.

### 2. Revenue Analysis
- Total revenue calculation.
- Monthly revenue trends.
- Month-over-month revenue analysis.

### 3. Product Analysis
- Top products by revenue.
- Top products by quantity sold.

### 4. Country Analysis
- Revenue contribution by country.
- Average order value by country.

### 5. Customer Intelligence
- RFM customer segmentation.
- Customer purchase frequency analysis.
- Revenue contribution by customer segment.

### 6. Cancellation Analysis
- Identified cancelled invoices.
- Analyzed cancellation impact on revenue.

### 7. Statistical Analysis
- Descriptive statistics.
- Correlation analysis.
- Revenue distribution analysis.

## 💡 Key Business Insights

- The United Kingdom contributes the highest revenue.
- DOTCOM POSTAGE generated the highest product-level revenue.
- Champions are the highest-revenue customer segment.
- Customer purchasing frequency differs across customer groups.
- Cancellation impact is approximately £893,979.73.
- Revenue and quantity show a strong positive correlation.

## 📌 Business Recommendations

- Focus retention strategies on Champions and Loyal customers.
- Develop re-engagement campaigns for At Risk customers.
- Investigate cancellation reasons to reduce revenue loss.
- Optimize product offerings based on revenue performance.
- Explore expansion opportunities in high-performing international markets.
- Personalize marketing campaigns using customer segmentation.

## 📁 Dataset

**Source:** UCI Machine Learning Repository — Online Retail Dataset

The dataset contains retail transaction records with invoice numbers, products, quantities, prices, customer IDs, dates, and countries.

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Install the required Python libraries:

```bash
pip install pandas numpy matplotlib seaborn openpyxl jupyter
```

3. Open Jupyter Notebook:

```bash
jupyter notebook
```

4. Open:

```text
notebooks/01_Retail_Revenue_Customer_Intelligence.ipynb
```

5. Run the notebook cells sequentially.

## 🏁 Conclusion

This project demonstrates practical data analytics skills using Python and real-world retail transaction data.

It covers data cleaning, exploratory data analysis, revenue analysis, customer segmentation, statistical analysis, and business insight generation.

The project highlights how data analytics can support business decision-making and improve customer intelligence.

## 👨‍💻 Author

**Sairam Peddi**

Data Analytics | Python | SQL | Power BI

## 🎓 Internship

**CodeAlpha — Data Analytics Internship**
