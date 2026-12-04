# EDA on Retail Sales

**OIBSIP · Data Analytics · Level 1, Task 1** · Thota Sai Pujitha

## Objective
Explore a year of retail transactions to understand sales trends, customer demographics and product performance, and turn the findings into business recommendations.

## Dataset
[Retail Sales Dataset](https://www.kaggle.com/datasets/mohammadtalib786/retail-sales-dataset) (Kaggle): 1,000 transactions, 9 columns (date, customer ID, gender, age, product category, quantity, unit price, total amount). The file is included at `data/retail_sales_dataset.csv`.

## Approach
1. **Data quality checks:** missing values, duplicates, and a check that `Total Amount = Quantity × Price per Unit`. Partial month (Jan 2024, 2 rows) excluded from trend charts.
2. **Feature engineering:** month, quarter, day of week, age group, price tier.
3. **Descriptive statistics:** mean, median, mode, standard deviation and skew for numeric columns; category shares.
4. **Time-series analysis:** monthly revenue with a 3-month rolling average, quarterly revenue and growth, category trends, day of week.
5. **Customer demographics:** gender and age-group revenue and order value, plus category preference by gender.
6. **Product analysis:** revenue share, units, average order value and basket-size mix by category.
7. **Heatmaps:** correlation matrix and a category × month revenue heatmap.
8. **Extra insight:** price-tier concentration, plus **significance tests** (chi-square, Kruskal-Wallis, Mann-Whitney U) to check whether demographic differences are real.
9. **Recommendations.**

## Key findings
| Metric | Result |
|---|---|
| Total revenue | 456,000 from 1,000 transactions |
| Average order value | 456 mean / 135 median (right-skewed) |
| Best / weakest month (2023) | May / September |
| Best quarter | Q4 2023 (Q3 weakest) |
| Top category | Electronics (34.4%); all three categories are close to a third each |
| **Premium items (300–500)** | **39.6% of transactions → 88.4% of revenue** |
| Gender / age effect on spend | Not statistically significant (all p > 0.4) |
| Strongest weekday | Saturday (highest revenue and order value) |

## Recommendations
1. **Protect and grow the premium tier.** Prioritise stock, visibility and bundles for 300/500-priced items, and use budget items to cross-sell into premium.
2. **Plan around the calendar.** Build stock and campaigns for the May and Q4 peaks, run targeted promotions in September and Q3, and use Saturday offers.
3. **Target by basket behaviour, not demographics.** Use price tier and basket size (for example "buy 3, get 1") instead of age or gender, and collect loyalty IDs so repeat-purchase analysis becomes possible.

## Visuals
| | |
|---|---|
| ![Monthly trend](outputs/02_monthly_trend.png) | ![Price tier insight](outputs/08_price_tier_insight.png) |
| ![Heatmaps](outputs/07_heatmaps.png) | ![Demographics](outputs/05_demographics.png) |

All charts are in [`outputs/`](outputs).

## How to run
```bash
pip install -r ../requirements.txt
jupyter notebook ThotaSaiPujitha_L1_Task1.ipynb
```

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, SciPy
