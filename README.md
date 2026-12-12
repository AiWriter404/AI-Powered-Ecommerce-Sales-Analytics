# 📊 AI-Powered E-commerce Sales Analytics

An end-to-end data analytics project focused on analyzing e-commerce transactions, identifying business trends, and generating actionable insights using Python and AI-assisted technologies.

## 📌 Project Overview

This project aims to develop an AI-powered sales analytics solution that transforms raw e-commerce transaction data into meaningful business insights.

Using Python, Pandas, NumPy, and data visualization techniques, the project will explore sales performance, customer purchasing behavior, product trends, and revenue patterns.

AI integration will help generate business insights and recommendations based on analytical results.

## 🎯 Project Objectives

- Analyze real-world e-commerce transaction data.
- Perform Exploratory Data Analysis (EDA).
- Identify and handle missing values and duplicate records.
- Clean and preprocess raw transaction data.
- Analyze sales and revenue performance.
- Identify top-performing products and categories.
- Explore customer purchasing behavior.
- Create interactive data visualizations.
- Generate AI-powered business insights.
- Produce downloadable analytical reports.

## 📂 Dataset Information

**Dataset:** Online Retail II

**Source:** UCI Machine Learning Repository

**Dataset Link:** https://archive.ics.uci.edu/dataset/502/online+retail+ii

**Dataset Description:**

The Online Retail II dataset contains historical transactional data from a UK-based online retailer.

| Attribute | Details |
|---|---|
| Total Records | 1,067,371 |
| Total Columns | 8 |
| Time Period | December 2009 – December 2011 |
| File Format | Excel |
| Country | United Kingdom and other countries |

### Dataset Columns

- Invoice
- StockCode
- Description
- Quantity
- InvoiceDate
- Price
- Customer ID
- Country

**Note:** The dataset does not contain product cost information. Therefore, revenue analysis will be performed using available transaction data. Actual profit analysis will require additional cost information or clearly documented assumptions.

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Programming and analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive charts |
| Google Gemini API | AI-generated business insights |
| Kaggle Notebooks | Development environment |
| Git & GitHub | Version control and project hosting |

## 📊 Project Modules

### 1. Data Loading & Inspection
- Import CSV and Excel datasets.
- Understand dataset structure.
- Inspect columns and data types.
- Generate initial statistical summaries.

### 2. Data Cleaning & Preprocessing
- Handle missing values.
- Identify and remove duplicate records.
- Handle cancelled transactions.
- Investigate negative quantities and prices.
- Convert and validate data types.

### 3. Exploratory Data Analysis (EDA)
- Analyze transaction patterns.
- Explore customer distribution.
- Identify product trends.
- Examine sales across different countries.
- Analyze monthly and yearly performance.

### 4. Sales & Revenue Analysis
- Calculate total revenue.
- Analyze order volume.
- Calculate average order value.
- Identify top-selling products.
- Compare sales performance across countries.
- Analyze monthly revenue trends.

### 5. Interactive Data Visualization
- Monthly sales trends.
- Product performance.
- Country-wise revenue.
- Customer purchasing patterns.
- Sales distribution and comparisons.

### 6. AI-Powered Business Insights
- Generate business performance summaries.
- Identify potential growth opportunities.
- Highlight underperforming products.
- Generate data-driven business recommendations.

### 7. Analytical Report Generation
- Export analytical reports in PDF format.
- Export cleaned datasets in CSV format.
- Generate Excel-based analytical summaries.

## 📁 Repository Structure

```text
AI-Powered-Ecommerce-Sales-Analytics/
│
├── AI-Powered-Ecommerce-Sales-Analytics.ipynb
│
├── data/
│   └── README.md
│
├── reports/
│   ├── README.md
│   ├── sales_analysis_summary.xlsx
│   ├── sales_analysis_report.pdf
│   └── ai_insights.txt
│
├── visualizations/
│   └── README.md
│
├── src/
│   └── README.md
│
├── README.md
├── requirements.txt
└── LICENSE
```

## 🚀 Project Development Status

**Current Progress:**

- [x] GitHub repository created.
- [x] Dataset selected.
- [x] Dataset loaded into Kaggle Notebook.
- [x] Initial dataset inspection completed.
- [x] Data cleaning and preprocessing.
- [x] Exploratory Data Analysis.
- [x] Sales and revenue analysis.
- [x] Interactive visualizations.
- [x] AI-powered business insights (Google Gemini).
- [x] Downloadable analytical reports (Excel, PDF, text).
- [ ] Final project documentation.

## 🔎 Key Findings

Results after cleaning (1,003,432 transaction rows, December 2009 to 9 December 2011):

| Metric | Value |
|---|---|
| Total revenue | 19,399,965 |
| Total orders | 39,514 |
| Average order value | 490.96 |
| Best month | November 2011 (1,452,116) |
| Weakest full month | February 2011 (507,867) |
| Top product | REGENCY CAKESTAND 3 TIER |
| United Kingdom share of revenue | 85.3% |
| Top export country | EIRE |
| Top 10 customers' share of known-customer revenue | 16.1% |

- Sales are seasonal: September to November brought about 36% of revenue in 2010.
- Most sales happen on weekdays between 10:00 and 15:00. Saturday has almost no records.
- About 22.6% of rows have no Customer ID, so customer analysis uses only the remaining rows.
- The dataset has no cost data, so these figures are revenue, not profit.

### Data cleaning decisions

- Removed 34,335 exact duplicate rows.
- Separated 19,104 cancelled invoices (Invoice starting with `C`) into their own table.
- Removed rows with zero or negative Quantity or Price, and non-product stock codes (POST, BANK CHARGES, AMAZONFEE and similar).
- Removed two very large orders (invoices 541431 and 581483) because they were fully cancelled later.

### Using the Gemini step

The AI insights section uses the `google-genai` package. Store your API key as a Kaggle Secret named `GEMINI_API_KEY`. Never write the key in the notebook or commit it to GitHub. The free tier has a small daily request limit, so the notebook sends one request only.

## 💡 Expected Outcomes

By completing this project, the solution will demonstrate practical skills in:

- Data Analysis and Exploratory Data Analysis.
- Python and Pandas.
- Data Cleaning and Preprocessing.
- Business Intelligence and Data Visualization.
- AI-assisted Business Analytics.
- Analytical Reporting.
- GitHub-based Project Management.

## 👨‍💻 Author

**Muhammad Umer**

Aspiring Data Analyst | Python | SQL | Data Visualization | AI-Assisted Analytics

### Connect With Me

- **GitHub:** https://github.com/AiWriter404
- **Kaggle:** https://www.kaggle.com/muhammadumer7804
- **LinkedIn:** https://www.linkedin.com/in/muhammad-umer-798886219/

## 📜 License

This project is licensed under the MIT License.

The original dataset is provided by the UCI Machine Learning Repository under the Creative Commons Attribution 4.0 International (CC BY 4.0) license. Please refer to the original dataset source for attribution requirements.

---

⭐ If you find this project useful, feel free to explore the repository and follow its development.
