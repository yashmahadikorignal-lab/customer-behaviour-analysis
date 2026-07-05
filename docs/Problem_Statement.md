> **Note:** This problem statement was reconstructed from the finished notebook, dashboard, and dataset — it wasn't an original brief written before the project started.

# Problem Statement — Customer Behaviour Analysis (Swiggy Order Data)

## Background

Swiggy order data spans hundreds of thousands of transactions across states, cities, and dish categories, with no consolidated view of consumer behavior, regional performance, or dietary preference trends. Understanding these patterns is a prerequisite for decisions about regional expansion, menu strategy, and operational staffing (e.g. peak-day planning).

## Objective

Analyze ~197,000 Swiggy order records using Python for data cleaning and exploratory analysis, then build an Excel-based interactive dashboard to communicate consumer behavior, regional performance, and dietary-preference trends to stakeholders.

## Problem Statement 1: EDA Requirements

- Core summary metrics: total sales, average rating, average order value, total rating count, total order count
- Monthly and weekly sales trend analysis
- Day-of-week order volume analysis, to identify peak ordering days
- A derived Veg / Non-Veg classification based on dish name keywords, to analyze dietary preference and its relationship to revenue
- Geographic analysis: revenue by state, and top cities by revenue
- Quarterly summary combining total sales, average rating, and order count

## Problem Statement 2: Dashboard Requirements

- KPI cards summarizing total sales, total orders, average rating, and other headline metrics, using custom iconography
- Visual breakdowns matching the EDA findings: monthly/weekly trends, veg vs. non-veg split, revenue by state/city, day-of-week activity

## Problem Statement 3: Data & Repository Requirements

- The raw dataset should be de-duplicated and validated before being treated as a source of truth for the KPIs above
- The repository should contain only the source data, notebook, dashboard file, and documentation — not local Python environments or build artifacts, which bloat the repository and aren't useful to anyone cloning it
