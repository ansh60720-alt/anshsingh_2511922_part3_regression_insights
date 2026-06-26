# Regression Based Business Insights & Model Interpretation

**Student Name:** Ansh Singh  
**Student ID:** 2511922  
**Repository:** anshsingh_2511922_part3_regression_insights

---

## Business Problem Summary

The leadership team of a retail chain is trying to figure out what, in practice, pushes monthly sales results around across their locations. They keep thinking about actions like increasing marketing spend, making sure inventory stays available, adjusting the way discounts are done, and even moving staff capacity from one store to another. There’s also this idea to focus on selected store types or maybe certain regions, depends on what the data seems to say.

In this part of the work, regression analysis is used to spot which variables show the strongest relationship with monthly sales and then turn that into evidence grounded recommendations.

---

## Dataset Description

**File:** `data/business_regression_data.xlsx`  
**Records:** 320 store-month observations  
**Time Period:** January 2025 – April 2025  
**Number of Stores:** 80 stores

| Column | Type | Description |
|--------|------|-------------|
| store_id | Categorical | Unique store identifier |
| month | Date | Month of observation |
| region | Categorical | Store region (East, North, South, West) |
| store_type | Categorical | Type of store (Residential, High Street, Airport, Mall) |
| marketing_spend | Numerical | Monthly marketing investment (£) |
| footfall | Numerical | Number of customer visits recorded in the month |
| avg_discount_pct | Numerical | Average discount percentage that was offered |
| staff_count | Numerical | Number of staff in store |
| inventory_availability_pct | Numerical | Percent of the time key items were actually in stock |
| competitor_distance_km | Numerical | Distance to nearest competitor (km) — 6 missing values |
| holiday_flag | Binary | 1 if month includes a public holiday 0 otherwise |
| customer_rating | Numerical | Average customer satisfaction rating —
