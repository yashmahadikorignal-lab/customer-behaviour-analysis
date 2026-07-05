# 🍔 Customer Behaviour Analysis: Swiggy Order Data (EDA & Interactive Dashboard)

A Python + Excel analysis of **197,403 Swiggy orders** (post-cleaning) generating **₹5.30 Crore** in revenue, uncovering customer ordering behavior, regional demand patterns, and dietary preference trends. See `docs/Problem_Statement.md` for the full requirements.

## 🎯 Overview

Swiggy order data on its own doesn't reveal which regions are performing best, when demand peaks, or how dietary preference relates to revenue — it needs cleaning, feature engineering, and visualization first. This project uses Python (pandas, Matplotlib, Seaborn, Plotly) in a Jupyter notebook for exploratory analysis, then consolidates the findings into an Excel-based interactive dashboard with custom KPI iconography.

## 📊 Dashboard / Key Visuals

KPI cards (total sales, total orders, average rating, and related metrics) with custom icons, plus visual breakdowns for monthly/weekly sales trends, veg vs. non-veg revenue split, revenue by state and top cities, and day-of-week order activity.

![Dashboard](images/dashboard_overview.png)

## 🗂️ Data

| Field | Description |
|---|---|
| Rows | 197,403 orders (post-cleaning; 197,430 raw, 27 duplicates removed) |
| Columns | 10 (State, City, Order Date, Restaurant Name, Location, Category, Dish Name, Price (INR), Rating, Rating Count) |
| Date range | Jan 2025 – Aug 2025 |
| Geography | 28 states, 28 cities |

## 🧹 Data Cleaning Process & Findings

1. **Verified no missing values** — zero nulls across all 10 columns.
2. **Fixed 27 exact duplicate rows** — added a `drop_duplicates()` step immediately after data load (new cell in `notebooks/swiggy EDA.ipynb`), before any summary statistic is calculated. Rows: 197,430 → 197,403. Total sales: ₹5,30,12,505.77 → ₹5,30,02,984.47 (a ₹9,521 difference from double-counted rows).
3. **Validated price outliers rather than treating them as errors** — 82 rows exceed ₹3,000 (up to ₹8,000), but inspection shows these are legitimate large-format items (e.g. "Kids Birthday Pizza Party" combos, gift hampers), not data entry mistakes.
4. **Fixed a category label typo** — "Brakefast" → "Breakfast" (5 rows), corrected with a `.replace()` in the same new cleaning cell.
5. **Noted the `Category` field's granularity** — it has 4,972 distinct values, which functions more like a specific menu-item grouping than a coarse category (e.g. "Snack" vs. "Chinese Rice" vs. "Chicken Momo" are all at the same field level). Worth keeping in mind before treating it as a clean top-level category for filtering.
6. **Noted that 79,094 rows (40%) have a `Rating Count` of 0** — meaning the `Rating` value for those rows is likely a restaurant-level default rather than a rating actually backed by review volume. Any average-rating calculation should ideally be weighted by `Rating Count` or exclude zero-count rows, rather than treating every row's rating as equally reliable.
7. **Clarified a mismatch between order-volume share and revenue share** — the veg/non-veg split is **70.7% veg by order volume** but **62.9% veg by revenue** (both recalculated post-cleaning; the fixes didn't change these shares meaningfully), meaning non-veg orders have a higher average order value. The original README's phrasing ("vegetarian orders dominated volume... ~63% of sales") blended these two different metrics into one figure; this version reports both explicitly.

## 🛠️ Tools & Techniques

- **Pandas** — data loading, groupby aggregations (monthly/weekly/quarterly trends, state/city revenue).
- **NumPy** — vectorized keyword-based Veg/Non-Veg classification via `np.where` + regex keyword matching.
- **Matplotlib & Seaborn** — static trend charts (monthly sales, day-of-week activity).
- **Plotly** — interactive pie and bar charts (veg/non-veg split, revenue by state, top cities).
- **Excel** — KPI-card dashboard with custom iconography, built on top of the Python-derived summary tables.

## 🔍 Key Findings / Insights

- **Bengaluru is the top revenue-generating city** (₹54.6L), noticeably ahead of Lucknow, Hyderabad, Mumbai, and New Delhi, which are tightly clustered between ₹28L–₹31L.
- **Saturday is the peak ordering day** (28,938 orders), with Sunday close behind — a clear weekend ordering pattern worth factoring into staffing/inventory planning.
- **Non-veg orders carry a higher average order value** despite being the minority by volume (29.3% of orders but 37.1% of revenue) — worth a per-order-value comparison as a follow-up analysis.
- Total sales of **₹5.30 Crore** across **197,403 orders** (post-cleaning) gives an average order value of roughly **₹268.50**.


## 📁 Repository Structure

```
customer-behaviour-analysis/
├── README.md
├── .gitignore
├── requirements.txt      # renamed from requirement.txt for convention
├── data/                 # swiggy_data.xlsx
├── notebooks/            # swiggy EDA.ipynb
├── dashboards/           # Swiggy Dashboard.xlsx
├── docs/                 # Problem_Statement.md
└── images/
    ├── dashboard_overview.png
    └── icons/            # custom KPI icons used in the dashboard
```

## 🚀 How to Reproduce

1. Create a virtual environment locally (don't commit it): `python -m venv venv`
2. Install dependencies: `pip install -r requirements.txt`
3. Open and run `notebooks/swiggy EDA.ipynb`.
4. Open `dashboards/Swiggy Dashboard.xlsx` to see the KPI dashboard built on the notebook's findings.

## 📈 Results / Impact

- Analyzed **197,403 orders** (post-cleaning; ₹5.30 Crore in revenue) across 28 states and 28 cities using Python and Excel.
- Identified and **fixed 2 data quality issues directly in the notebook** (27 duplicate rows, a category label typo), plus a 349 MB committed virtual environment removed from the repository entirely.
- Delivered a KPI-driven Excel dashboard with custom iconography, translating notebook-level analysis into a stakeholder-ready view.
