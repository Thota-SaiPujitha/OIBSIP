# Customer Segmentation with RFM and K-Means

**OIBSIP · Data Analytics · Level 1, Task 2** · Thota Sai Pujitha

## Objective
Segment the customers of an online retailer by purchasing behaviour (**Recency, Frequency, Monetary**) using K-Means clustering, profile each segment, and recommend a marketing action for each.

## Dataset
[Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) (UCI Machine Learning Repository, also on Kaggle): 541,909 transaction lines from a UK-based online gift retailer, Dec 2010 – Dec 2011.
A compressed copy is included at `data/OnlineRetail.csv.gz`. The notebook also accepts the Kaggle file `Online Retail.xlsx` if you place it in `data/`.

## Approach
1. **Cleaning:** removed rows without a customer ID, cancelled invoices, non-positive quantity or price, and duplicates. **392,692 rows and 4,338 customers** remain, with a step-by-step cleaning log.
2. **RFM table:** Recency (days since the last order, measured from a snapshot date), Frequency (distinct invoices), Monetary (total spend).
3. **Transformation:** a `log1p` transform for the heavy skew (Monetary skew about 19), then **StandardScaler**.
4. **Choosing k:** the **Elbow Method** (inertia for k = 1–10), cross-checked with **silhouette scores**. Chosen **k = 4**.
5. **K-Means clustering** and **automatic segment naming** from the cluster centroids, so labels stay correct if the model is re-run.
6. **Validation** against classic 1–5 RFM quintile scores.
7. **Visuals:** scatter plots, PCA projection, snake plot, and a relative-importance heatmap.
8. **Marketing recommendations** and export of `outputs/customer_segments.csv`.

## Segments
| Segment | % of customers | % of revenue | Median recency (days) | Median orders | Median spend (GBP) | Action |
|---|---|---|---|---|---|---|
| **Champions** | 16.3% | **64.7%** | 8 | 10 | 3,723 | VIP/loyalty tier, early access, referrals |
| **Loyal, Cooling Off** | 27.0% | 23.8% | 55 | 4 | 1,342 | Personalised re-engagement and bundle offers |
| **New & Promising** | 19.3% | 5.1% | 17 | 2 | 467 | Onboarding emails, second-order incentive |
| **Hibernating / Lost** | 37.3% | 6.3% | 177 | 1 | 298 | Low-cost automated win-back campaign |

**Why k = 4:** the elbow bends at k = 3–4, the silhouette score is unchanged from k = 3 (0.34), and k = 4 separates *new* low-spend customers from *lost* ones, two groups that need opposite actions.

## Visuals
| | |
|---|---|
| ![Elbow](outputs/03_elbow_silhouette.png) | ![Segments](outputs/04_segments_scatter.png) |
| ![Snake plot](outputs/05_snake_plot_heatmap.png) | ![Segment value](outputs/06_segment_value.png) |

All charts are in [`outputs/`](outputs).

## How to run
```bash
pip install -r ../requirements.txt
jupyter notebook ThotaSaiPujitha_L1_Task2.ipynb
```

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn (KMeans, StandardScaler, PCA, silhouette_score)
