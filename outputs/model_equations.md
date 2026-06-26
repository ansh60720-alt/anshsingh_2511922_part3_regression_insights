Model Equations  regression analysis on monthly sales, ok so starting with the dummy variable approach, because yeah you can’t just plug categorical stuff straight into regression, not like that.

## Dummy Variable Approach, what are dummy variables?
Basically, categorical variables get converted into dummy variables, like 0 or 1 indicators, so the regression can actually “count” the effect of each category.  

## Dummy variables created, a bit of setup
### 1. Region (4 categories → 3 dummies)
Reference category is **East** , it’s omitted on purpose to avoid the dummy variable trap, you know the one.

So we end up with these dummies, and they read as “this store is in X or it isn’t”.

| Variable Name | Meaning |
|---|---|
| `region_North` | 1 if store is in North 0 otherwise |
| `region_South` | 1 if store is in South 0 otherwise |
| `region_West` | 1 if store is in West 0 otherwise |

Why East as reference? East ends up having the most stores n=104 so it feels like a sensible baseline. That means all the region coefficients tell you how much more or less a store in that region sells, compared to an East store, while holding the other variables fixed or “constant-ish”.

### 2. Store Type (created but not kept in final model)
There were store type dummies, they were made but they did not make it into the final model, because the model needed to stay pretty compact, parsimonious. The reference category was **Residential**, since it’s the most common.

| Variable Name | Meaning |
|---|---|
| `type_Airport` | 1 if Airport store, 0 otherwise |
| `type_HighStreet` | 1 if High Street store, 0 otherwise |
| `type_Mall` | 1 if Mall store, 0 otherwise |

In plain terms, they’re currently excluded, even if we did the residual check. The residual analysis kind of hints that they should be considered in a later version of the model, like future iterations.

---

## Simple regression equations, just a straightforward first pass
### Model 1: Marketing Spend → Monthly Sales
**Equation:**  
`Monthly Sales = 560,777.35 + 2.13 × Marketing Spend`

Then the parameters go like this,
