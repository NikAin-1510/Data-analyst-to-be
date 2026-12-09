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

- 💰 **Total revenue of RM18.2K from about 2K orders** across 8 outlets.
- 🏆 **Top outlets:** Drive-Thru Shah Alam and Street Outlet Ipoh Old Town led revenue at about RM2.5K each. Drive-Thru Johor Bahru and Mall Outlet Gurney were lowest at about RM2.0K.
- 🍝 **Most profitable items:** Spaghetti Carbonara (RM1.6K gross profit) and Beef Burger (RM1.5K), followed by Nasi Lemak Special, Chicken Rice and Brownie.
- 🪑 **Dine-in is the main channel**, making up 48.8% of quantity sold. Takeaway (26.4%) and delivery (24.7%) are almost equal.
- ⏰ **Two clear peak periods:** lunch at 11 AM (the busiest hour, with 330 orders) and dinner from 5–7 PM. Mondays were the busiest day (366 orders) and Tuesdays the quietest (249).
- ⭐ **Customer ratings:** Street Outlet Kuching had the highest rating (about 4.1). Drive-Thru Johor Bahru had the lowest (about 3.8) and was also among the lowest in revenue, so it's the outlet most in need of attention.

## ✅ Recommendations

- Add more staff and prepare food ahead of the **11 AM lunch rush and the 5–7 PM dinner peak**.
- Promote **Spaghetti Carbonara and Beef Burger** as featured items or in combos to raise profit further.
- Look into service quality at **Drive-Thru Johor Bahru**, since low ratings may be holding back its sales.
- Run **Tuesday promotions** to bring in more customers on the slowest day.

## 📂 Files

| File | Description |
|---|---|
| `Day5_NIK_AIN_CB23043.pbix` | Power BI report file |
| `data/` | Raw CSV files |
| `Makan_Group_Dashboard.png` | Screenshot of the dashboard |
