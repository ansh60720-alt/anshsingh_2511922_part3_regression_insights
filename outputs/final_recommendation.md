## Business Recommendation – Retail Chain Sales, kind of

**Prepared by:** Business Analytics Team  
**Project:** Regression based business insights & model interpretation  
**Dataset:** 320 store month records across 4 regions and 4 store categories

---

### 1. What seems most linked with monthly sales?

From the regression results, these variables show the strongest connections to monthly sales, overall.

#### 🥇 Footfall, basically the loudest signal
- **Correlation with sales:** 0.86, very high
- **R² from a single variable regression:** 0.736
- **Coefficient:** £33.87 per each extra visitor
- **Takeaway:** this is the single biggest driver. So, each additional shopper coming in tends to line up with about £33.87 more monthly revenue.  

#### 🥈 Marketing Spend, still a lever
- **R² from simple regression:** 0.167
- **Coefficient in the full model:** £1.19 for each £1 spent
- **Takeaway:** the effect is statistically positive. The “return” looks a bit modest once you control for the other variables, but it’s still there.

#### 🥉 Inventory Availability %, noticeably important
- **Coefficient:** £2,818 for a 1% improvement
- **Takeaway:** for a 10% bump in inventory availability, the model suggests roughly £28,180 extra monthly sales. When stock is missing, sales basically fall off a cliff.  

#### 🏷️ Region, somewhat mixed but not totally random
- **South vs East:** +£21,940 (p=0.003 ✅)
- **West vs East:** +£17,491 (p=0.008 ✅)
- **North vs East:** +£10,547 (p=0.148 ❌, not statistically confident)

---

### 2. What should leadership actually focus on?

| Priority | Variable | Action plan |
|---|---|---|
| **High** | Footfall | Do things that raise store traffic—events, loyalty, targeted offers, maybe tighter local partnerships, you know, get the crowd in the door  |
