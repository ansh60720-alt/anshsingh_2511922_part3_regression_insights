Residual Analysis – Monthly Sales Prediction

Model Used

Multiple Regression Model: monthly_sales equals 131460.31 plus 1.19 times marketing_spend plus 33.87 times footfall plus 2818.21 times inventory_availability_pct plus 10547.38 times region_North plus 21940.49 times region_South plus 17491.37 times region_West.

Reference category for region: East



How Residuals Are Calculated

Residual equals Actual Monthly Sales minus Predicted Monthly Sales.

A positive residual indicates that the store did better than what the model forecasted. .

When a residual value is negative it shows that actual sales were lower than what was forecasted by the model.



Top 5 Records with Largest Positive Residuals

These stores outperformed model predictions significantly:

| Store ID | Month | Store Type | Region | Real Sales (£) | Forecasted Sales (£) | Difference (£) |.

||||||||
| STR- 1028 | Apr 2025 | Mall | East | 713,611 | 590,072 | +123,539 |.
| STR- 1026 | Apr 2025 | Mall | East | 625,514 | 511,046 | +114,468 |.
| STR- 1051 | Feb 2025 | Airport | East | 787,716 | 676,940 | +110,775 |.
| STR- 1073 | Mar 2025 | Residential | East | 813,317 | 714,345 | +98,972 |.
| STR- 1021 | Mar 2025 | Mall | West | 727,242 | 637,965 | +89,277 |.

Business Interpretation of Positive Residuals

These stores are over- acting contrary to expectations based on visitor counts, advertising budgets, and stock amounts. Potential reasons might be:.

- Stores at malls and airports (STR-1028, STR-1026, STR-1051) might gain from impulse purchases, larger baskets, or better product mixes that the model does not capture.
- April seasonal events such as spring sales and school breaks could have increased Mall store performance in the East area.
- Such outlets might possess very capable shop supervisors, regional sales pushes, or faithful client groups which are not shown inside the numeric forecasters.
- Model might under-predict Mall and Airport stores, implying `store_type` dummies could boost accuracy.



Top 5 Records with Largest Negative Residuals

These stores underperformed model predictions significantly:

| Store ID | Month | Store Type | Region | Actual Sales (£) | Predicted Sales (£) | Residual (£) |.

||||||||
| STR- 1017 | Mar 2025 | High Street | West | 685,379 | 848,156 | −162,777 |.
| STR- 1012 | Jan 2025 | Residential | West | 595,468 | 736,452 | −140,984 |.
| STR- 1023 | Feb 2025 | Mall | South | 627,172 | 749,340 | -122,168 |.
| STR- 1009 | Jan 2025 | Residential | North | 641,865 | 760,877 | −119,012 |.
| STR- Feb 2025 | 1077 | Residential | South | 538,376 | 649,612 | -111,236 |.

Business Interpretation of Negative Residuals

These stores are significantly under- working even though possessing customer traffic, ad spending, and stock amounts needed for greater revenue. Potential reasons:

- High Street and Residential outlets within West (STR-1017, STR-1012) could encounter intense regional rivalry, diminished shopper interest, or inadequate retail performance.
- Low performance in January (STR-1012, STR-1009) often follows holidays, and the model might miss seasonal slumps entirely.
- South region Mall outlets (STR-1023) show conversion problems; heavy traffic yet poor revenue points to pricing, assortment, or service faults.
- Such outlets might require an operational audit to examine why visitor numbers and spending fail to convert into anticipated revenue figures.



Model Under/Over-Prediction Assessment

| Pattern | Observation |
|||
Mall stores | Model consistently over-predicts them (positive residuals) — model might undervalue Mall's premium sales potential |.

High Street/Residential | Usually fall short of forecasts — models wrongly guess high sales for these shops|.

West region | Mixed outcomes — certain units outperform, others lag badly behind |.

| January months | Small drift to negative residuals — seasonal impacts not entirely grasped |.

Recommendation

Introducing store_type dummies into that multiple regression model might lower those systematic residual patterns and boost model accuracy.



Summary

Residual analysis shows that even though the model accounts for 81.1% of sales variance, it under-forecasts Mall and Airport locations but over-estimates certain High Street and Residential ones. Leaders must apply these residuals to find particular shops needing review — including top performers (so they can learn and copy wins) plus low performers (so issues can be found and solved).
