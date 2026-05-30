# Task 5: Problem Order Risk Analysis and Recommendation System

## Description

This project focuses on creating an insight-based recommendation system using a cleaned e-commerce order dataset.

A problem order is defined as an order that was either cancelled or returned.

The main goal is to identify which products, payment methods, referral sources, coupon usage types, and price categories have higher cancellation or return risk.

This task helps convert order data into useful business recommendations that can support decision-making and help reduce cancellations and returns.

## Project Files

```text
task-05-problem-order-risk-analysis/
│
├── README.md
├── requirements.txt
├── data/
│   └── processed/
│       └── cleaned_orders.csv
├── notebooks/
│   └── 05_problem_order_risk_analysis.ipynb
└── outputs/
    ├── figures/
    └── reports/
```

## Key Activities

- Loaded the cleaned e-commerce order dataset.
- Removed pending orders because their final outcome was not known.
- Created a `ProblemOrder` column.
- Created coupon usage and price category features.
- Calculated risk summaries by product, payment method, referral source, coupon usage, and price category.
- Created problem order risk charts.
- Generated automatic business recommendations.
- Saved risk summary reports.

## Risk Analysis Categories

The analysis was performed based on:

- Product
- Payment method
- Referral source
- Coupon usage
- Price category

For each category, the following values were calculated:

- Total orders
- Problem orders
- Problem order rate
- Problem order percentage

## Technologies Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## How to Run

### 1. Create a virtual environment

```bash
python -m venv .venv
```

### 2. Activate the virtual environment

For Windows PowerShell:

```bash
.\.venv\Scripts\Activate.ps1
```

### 3. Install required packages

```bash
pip install -r requirements.txt
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open this notebook:

```text
notebooks/05_problem_order_risk_analysis.ipynb
```

Run the notebook cells from top to bottom.

## Input Dataset

The cleaned dataset is used from:

```text
data/processed/cleaned_orders.csv
```

## Output

Risk analysis charts are saved inside:

```text
outputs/figures/
```

Risk summary reports are saved inside:

```text
outputs/reports/
```

Generated reports include:

- product_risk_summary.csv
- payment_method_risk_summary.csv
- referral_source_risk_summary.csv
- coupon_usage_risk_summary.csv
- price_category_risk_summary.csv
- business_recommendations.txt

## Business Value

This project helps an e-commerce business:

- Identify products with higher cancellation or return rates.
- Review payment methods that may be linked with problem orders.
- Understand which referral sources bring higher-risk orders.
- Compare coupon-based orders with non-coupon orders.
- Monitor price categories that have higher problem order rates.

## Conclusion

The Problem Order Risk Analysis and Recommendation System provides meaningful business insights from the dataset.

Instead of only showing raw data, this task converts order information into useful recommendations that can support business decisions and help reduce cancellations and returns.
