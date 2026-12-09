# 🐍 Python Data Analysis (Google Colab)

**Tools:** Python · pandas · NumPy · matplotlib · scikit-learn · Google Colab

## Project Overview

This folder contains the Google Colab notebooks I completed during the **Data Analytics for Freelancers** course (UTM Big Data Centre). They cover the full analytics workflow in Python: profiling and cleaning data, exploring patterns, calculating KPIs, building simple models and turning results into business recommendations.

## 📓 Notebooks

| Notebook | Open |
|---|---|
| Module 1 | [Open in Colab](https://colab.research.google.com/drive/1AeqHL3EOQsyzxvyncscWlgcmrX1qLv8q) |
| Module 2 | [Open in Colab](https://colab.research.google.com/drive/1O89P235UlLx0fbviI78ECURmJuNKliIS) |
| Module 3 | [Open in Colab](https://colab.research.google.com/drive/1coRrMgR5pEzpuI3VlATK4TdH736OU8Oy) |
| Module 4 | [Open in Colab](https://colab.research.google.com/drive/128M3fvivIbkru9WU_qdKoAWxQAAkZUiC) |
| ⭐ Rumahku Living Sales Analysis (main project) | [Open in Colab](https://colab.research.google.com/drive/1sKxlQ23witCFTQmfg-x5CBjXGgRIV0AO) |

## 🛠️ Skills Practised

- **Data profiling:** checked data types, missing values, duplicates and value ranges with pandas
- **Data cleaning:** removed duplicates, handled nulls and filtered invalid rows
- **Exploratory data analysis (EDA):** used group-bys and aggregations to find patterns and trends
- **Statistics and modelling:** correlation, linear regression and logistic regression
- **Visualisation:** histograms, box plots, bar and line charts, scatter plots and a dashboard prototype

---

# ⭐ Main Project: Rumahku Living Sales Analysis

Rumahku Living is a fictional Malaysian home-goods online store. I analysed six months of orders (January–June) to find what drives sales and what the business should do next.

> The dataset is synthetic (5,000 orders), generated in the notebook for practice.

![Rumahku Living dashboard](images/rumahku_dashboard.png)

## 🧹 Data Cleaning

The raw export had **5,060 rows**, which became **4,975 clean rows** after:

- Removing **60 duplicate rows**, which would have counted **RM5,435** in revenue twice
- Filling **40 blank regions** with "Unknown", so the orders were kept
- Dropping **25 orders with no value** from revenue calculations
- Writing a short data health report so every removed row is explained

## 📊 Key KPIs

| KPI | Value |
|---|---|
| Total Revenue | RM547,704 |
| Orders | 5,000 |
| Average Order Value | RM109.54 |
| Median (typical) Order Value | RM67.13 |
| Profit Margin | 35% |
| Repeat Customer Rate | 25% |

## 💡 Key Insights

- 📉 **Orders are right-skewed:** the typical order is RM67, but a few large VIP orders pull the average up to RM110.
- 👑 **VIP customers drive the business:** they place 10% of orders but bring in **39% of sales**.
- 🛒 **Bigger baskets mean bigger orders:** each extra item adds about **RM70** to an order (R² = 0.85).
- 🏷️ **Discount and basket size move together** (correlation 0.79). Bigger baskets most likely earn bigger discounts, rather than discounts causing bigger baskets.
- 📅 **April was the weakest month** (RM70K): fewer people ordered, but each order was about the same size. June was the strongest (RM112K).
- 🤖 **Repeat-customer model:** 79% accuracy against a 71% baseline (AUC 0.77). I chose a 0.3 threshold so it catches **306 repeat buyers instead of 177**, because missing one costs about RM132 while a wasted voucher costs only about RM10.

## 📸 Charts

**Most orders are small, with a long tail of big VIP orders**

![Order value distribution](images/order_value_distribution.png)

**Bigger discounts go with bigger baskets (R² = 0.62)**

![Discount vs basket size](images/discount_vs_basket.png)

**The repeat-customer model does much better than guessing (AUC 0.77)**

![ROC curve](images/roc_curve.png)

## ✅ Recommendations

1. **Run a promotion every month** to avoid slumps like April's, which could protect about RM25K per dip.
2. **Start a VIP loyalty club** to keep the 10% of customers who bring in 39% of sales.
3. **Give first-time buyers a voucher** for their second purchase, since only 14% of them come back on their own.

## 📂 Files

| File | Description |
|---|---|
| `Python_Companion_RumahkuLiving_NIK_AIN.ipynb` | Main project notebook with code, outputs and my answers |
| `images/` | Chart screenshots used in this README, including the one-page dashboard |
