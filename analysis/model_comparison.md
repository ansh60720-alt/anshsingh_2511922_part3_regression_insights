Model Comparison: Regression Analysis on Monthly Sales

Overview

This paper contrasts every regression model created to identify factors influencing monthly sales figures within retail locations.



Model 1: Simple Regression – Marketing

| Item | Detail |
|||
| Model Title | Basic Regression - Promotion |.

| Dependent Variable | monthly_sales |
| Independent Variable | marketing_spend |
| R-squared | 0.1672 |
| Coefficient | 2.1296 |
| P-value | < 0.001 (Significant) | Business Utility | Moderate. Each additional pound spent on advertising raises monthly revenue by roughly £2.13. This link holds statistical weight, yet advertising expenditure accounts for merely 16.7 percent of sales variance—numerous other elements are relevant too.

Limitations | Fails to consider traffic, shop kind, area, personnel levels, or stock counts. Probably exaggerates marketing's separate influence too much. |.



Model 2: Simple Regression – Footfall

| Item | Detail |
|||
| Model Title | Basic Regression – Visitor Count |.

| Dependent Variable | monthly_sales |
| Independent Variable | footfall |
| R-squared | 0.7363 |
| Coefficient | 35.68 |
| P-value | < 0.001 (Significant) | Business Utility | High. Visitor numbers account for 73.6% of monthly sales variance. One extra person brings about £35.68 more monthly revenue. It stands as the top predictor alone. |.

Limitations | Neglects shop quality, marketing spend, and area variations. A location with many people yet bad stock might fail to turn guests into buyers. |.



Model 3: Multiple Regression –  Traffic plus Advertising plus Stock plus Area Controls.

| Item | Detail |
|||
| Model Name | Complete Regression Model with Many Variables |.

| Dependent Variable | monthly_sales |
| Independent Variables | marketing_spend, footfall, inventory_availability_pct, region_North, region_South, region_West |.

| R-squared | 0.8114 | Significant Variables | footfall (p<0.001), marketing_spend (p<0.001), inventory_availability_pct (p<0.001), region_South (p=0.003), region_West (p=0.008) |.

| Weak Variables | region_North (p=0.148 — not statistically significant at 5% level) |.

Business Utility | High. The model accounts for 81.1 percent of sales variance. Results indicate that customer visits, advertising expenditure, and stock levels each separately influence revenue. Southern and Western areas outperform the Eastern baseline region substantially. |.

Limitations | Lacks store_type dummies, staff_count, or holiday effects. Gaps in competitor_distance_km and customer_rating received imputation. Regression alone cannot prove causation.



Summary Comparison Table

| Model | Variables | R-squared | Key Significant Variables | Business Value|.

||||||
| Simple:  Expenditure on Marketing | marketing_spend | 0.1672 | marketing_spend | Low to Moderate |.
| Simple:  Traffic | traffic | 0.7363 | traffic | High |.
| Multiple:  Complete Model | footfall, marketing_spend, inventory_availability_pct, region dummies | 0.8114 | footfall, marketing_spend, inventory_availability_pct, region_South, region_West | Very High |.



Conclusion

Multiple Regression Model chosen as final selection. Offers greatest explanatory strength (R² = 0.811) while handling many business factors at once. Most helpful tool available for leadership choices today.

