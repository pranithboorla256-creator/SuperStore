# SalesVision – Sales Performance & Business Intelligence

SalesVision is a local, interactive sales analytics and data storytelling app built with Streamlit. Upload a Superstore-style CSV or Excel workbook to explore sales, profit, time trends, products, regions, customers, discounts, shipping, and data quality. The app does not generate sample business results when no dataset is available.

## Problem and objectives

Raw transaction exports are difficult to interpret consistently. SalesVision turns uploaded records into filterable KPIs, interactive visualizations, evidence-based findings, and a downloadable executive report. Its goals are to help users assess performance, locate profitable and loss-making areas, understand data quality, and frame practical next investigations.

## Features

- Six dynamic KPIs: sales, profit, distinct orders, quantity, average order value, and profit margin.
- Date, region, state, category, subcategory, customer segment, and ship mode filters.
- Sales and profit trends, year comparisons, category and product rankings, geographic comparisons, customer contributions, and discount/profit relationships.
- Automated findings calculated from the filtered data. Correlation is explicitly described as association, not causation.
- Data quality reporting for missing values, duplicates, types, numeric summaries, coercion notes, and IQR outlier counts.
- CSV downloads for filtered, normalized, and summary data; PDF executive report; chart PNG export through Plotly's chart toolbar where supported.
- CSV and Excel upload with common Superstore column aliases.

## Technology stack

Python 3.11+, Streamlit, Pandas, NumPy, Plotly, OpenPyXL, and ReportLab.

## Dataset

SalesVision accepts `.csv`, `.xlsx`, and `.xls`. At minimum, include `Sales` and `Profit`; `Order ID` supports distinct order counts. For full analysis, include order and ship dates, product, category, region/state, customer segment, quantity, discount, and ship mode. Common spacing and punctuation variations in column names are recognized. Missing or invalid values are reported; source records are not silently removed.

If `data/Superstore.csv` is added to the project, it is intended as the default dataset. Otherwise, upload a dataset in the sidebar. This repository currently contains no bundled dataset.

## Installation and run

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

## Dashboard screenshots

Run the app with a valid dataset, then capture the Executive Dashboard and Business Storytelling pages here.

## Business insights

The insights section calculates leaders and low performers from the current filtered records, including category and regional performance, monthly extremes, product performance, and discount/profit correlation when columns permit. Recommendations are investigation priorities and are accompanied by the figures that motivate them; they are not causal claims.

## Project structure

```text
SalesVision/
├── app.py
├── requirements.txt
├── README.md
└── utils/
    ├── __init__.py
    ├── analytics.py
    ├── data_loader.py
    └── pdf_report.py
```

## Future enhancements

- Bundle a licensed Superstore source file and enable automatic local discovery.
- Add automated app tests, richer geographic validation, and consistent report charts.
- Add optional SQLite storage and configurable data refresh workflows.
