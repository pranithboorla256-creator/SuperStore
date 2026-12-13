# SalesVision – Sales Performance & Business Intelligence

SalesVision is an interactive sales analytics and data storytelling application built using Python and Streamlit. It transforms Superstore sales data into meaningful business insights through interactive dashboards, KPIs, charts, and downloadable reports.

## Project Overview

Raw sales transaction data can be difficult to understand and analyze. SalesVision helps users explore sales performance, profitability, product trends, regional performance, customer behavior, discounts, shipping, and data quality through an interactive dashboard.

The application does not generate fake business results when no dataset is available.

## Features

- Six dynamic KPIs: Total Sales, Total Profit, Total Orders, Quantity Sold, Average Order Value, and Profit Margin.
- Interactive filters for date, region, state, category, subcategory, customer segment, and shipping mode.
- Monthly sales and profit trends.
- Product category and subcategory analysis.
- Regional and customer performance analysis.
- Discount and profitability analysis.
- Automated business insights and recommendations.
- Data quality analysis, including missing values, duplicates, data types, and outliers.
- CSV and Excel dataset uploads.
- CSV downloads and PDF executive report generation.
- Interactive Plotly visualizations.

## Technology Stack

- Python
- Streamlit
- Pandas
- NumPy
- Plotly
- OpenPyXL
- ReportLab

## Dataset

**Dataset Name:** Superstore Sales Dataset

**Supported formats:** CSV, XLSX, XLS.

The application supports common Superstore column variations and validates uploaded datasets before analysis.

### Dataset Download

<!-- Upload your Superstore.csv file to GitHub and add its link here. -->

**Dataset:** [[Sample - Superstore.csv](https://github.com/user-attachments/files/36290496/Sample.-.Superstore.csv)](#)

### Dataset Preview

<!-- Add your dataset screenshot or preview here. -->

![Superstore Dataset Preview](images/dataset-preview.png)

## Dashboard Screenshots

<!-- Upload your dashboard screenshots to the images folder and add them below. -->

### 1. Executive Dashboard

![Executive Dashboard](images/executive-dashboard.png)

### 2. Sales Performance

![Sales Performance](images/sales-performance.png)

### 3. Product Analysis

![Product Analysis](images/product-analysis.png)

### 4. Regional Analysis

![Regional Analysis](images/regional-analysis.png)

### 5. Customer Analysis

![Customer Analysis](images/customer-analysis.png)

### 6. Profitability Analysis

![Profitability Analysis](images/profitability-analysis.png)

### 7. Data Quality

![Data Quality](images/data-quality.png)

### 8. Business Storytelling

![Business Storytelling](images/business-storytelling.png)

### 9. Reports and Downloads

![Reports and Downloads](images/reports.png)

## Project Report (PDF)

The final Task 2 report contains:

- Project overview and objectives.
- Dataset description.
- Technology stack.
- Dashboard screenshots.
- Key business findings.
- Data storytelling.
- Business recommendations.
- Conclusion and interview questions.

**Download Report:** [SalesVision Task 2 PDF Report](#)

<!-- Upload your PDF to GitHub and replace the link above with its actual URL. -->

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/SuperStore.git
```

### 2. Navigate to the project

```bash
cd SuperStore
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the environment

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the application

```bash
streamlit run app.py
```

Open the local URL provided by Streamlit in your browser.

## Business Insights

SalesVision generates data-driven findings from the currently selected dataset and filters, including:

- Highest revenue-generating category.
- Most profitable category.
- Best-performing region.
- Top-selling products.
- Loss-making products.
- Monthly sales trends.
- Customer segment contributions.
- Discount and profitability relationships.

Recommendations are based on observed figures. Correlation is not treated as proof of causation.

## Project Structure

```text
SalesVision/
│
├── app.py
├── requirements.txt
├── README.md
│
├── data/
│   └── Superstore.csv
│
├── reports/
│   └── SalesVision_Task2_Report.pdf
│
├── images/
│   ├── dataset-preview.png
│   ├── executive-dashboard.png
│   ├── sales-performance.png
│   ├── product-analysis.png
│   ├── regional-analysis.png
│   ├── customer-analysis.png
│   ├── profitability-analysis.png
│   ├── data-quality.png
│   ├── business-storytelling.png
│   └── reports.png
│
└── utils/
    ├── __init__.py
    ├── analytics.py
    ├── data_loader.py
    └── pdf_report.py
```

## Future Enhancements

- Advanced sales forecasting.
- Customer segmentation.
- Automated scheduled reports.
- Enhanced geographical visualizations.
- Additional business intelligence metrics.
- Cloud deployment.

## Project Information

**Project Name:** SalesVision – Sales Performance & Business Intelligence

**Task:** Task 2 – Data Visualization and Storytelling

**Domain:** Data Analytics

**Developed Using:** Python, Streamlit, Pandas, NumPy, and Plotly

---

*SalesVision – Transforming Sales Data into Actionable Business Insights.*
