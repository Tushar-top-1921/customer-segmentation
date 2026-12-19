# Customer Segmentation Project

**Goal:** Segment customers based on behaviour and demographics.
**Tools:** Python (pandas, scikit-learn, matplotlib, seaborn)

## Approach
1. Built a customer dataset (1,500 customers; age, gender, income, purchase frequency, average order value, recency, discount usage). Cleaned duplicates and missing income values.
2. Engineered `TotalSpend = frequency x average order value` (RFM style).
3. Standardised features and ran K-Means for k = 2..9, comparing elbow and silhouette scores. k = 2 only splits "big vs small", so k = 4 was chosen for actionable segments.
4. Profiled each cluster and visualised with PCA (2D), box plots and a heatmap.

## Segments found
| Segment | Share | Who they are | Suggested action |
|---|---|---|---|
| VIP / High-value | 24% | ~40 yrs, high income, 14 orders/yr, avg order ~221, bought recently | Loyalty perks, early access |
| Regular / Steady | 30% | ~36 yrs, mid income, ~6 orders/yr | Cross-sell, membership nudges |
| Deal seekers | 31% | ~24 yrs, low income, 80% orders use discounts | Coupons, flash sales |
| At-risk / Lapsing | 15% | ~55 yrs, ~2 orders/yr, last bought ~110 days ago | Win-back offers, feedback survey |

## Insights
- The VIP group is about a quarter of customers but spends roughly 6x more than a regular customer.
- Deal seekers buy often but at low value and depend on discounts.
- At-risk customers are the cheapest to try to recover with targeted offers.

## Files
`customer_segmentation.py` (full code), `customers_segmented.csv`, `segment_profile.csv`, `charts/` (7 plots).
Note: data is synthetic. To use a real dataset (e.g. Kaggle "Mall Customers" or "Online Retail"), replace `make_data()` with `pd.read_csv(...)` and adjust the feature list.
