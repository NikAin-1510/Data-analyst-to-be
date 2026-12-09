# 🍽️ Makan Group Restaurant Sales Dashboard

**Tool:** Microsoft Power BI · **Data:** sales_lines.csv, outlets.csv, menu_items.csv

## Project Overview

A Power BI dashboard built as the mini capstone project for a Data Analytics course. It analyses sales from a restaurant chain to answer one business question: **which outlets, menu items, order types and hours bring in the most profit?**

![Dashboard preview](Makan_Group_Dashboard.jpg)

## 🧹 Data Cleaning (Power Query)

The raw sales data went from **1,312 rows to 1,289 clean rows** after:

- Removing duplicate transactions
- Standardising inconsistent order type labels
- Removing rows with negative quantities and an invalid menu item
- Fixing out-of-range customer ratings
- Keeping true blanks as null instead of filling in guesses

## 🧩 Data Model

- **Star schema:** `sales_lines` as the fact table, linked to `outlets` and `menu_items`
- Calculated columns for hour, day and month to support time-based analysis

## 📐 Key DAX Measures

`Total Revenue` · `Food Cost` · `Gross Profit` · `GP Margin %` · `Food Cost %` · `YTD Revenue`

## 💡 Key Insights

- Profit depends on more than outlet size: a **40-seat drive-thru earned more than a 120-seat mall outlet**.
- The dashboard highlights the most profitable outlets, menu items and order types, and the peak sales hours.
- These findings led to recommendations on staffing, menu focus and outlet strategy.

## 📂 Files

| File | Description |
|---|---|
| `Makan_Group_Dashboard.pbix` | Power BI report file |
| `data/` | Raw CSV files |
| `dashboard-preview.png` | Screenshot of the dashboard |
