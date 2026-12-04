# OIBSIP: Oasis Infobyte Internship Projects

**Intern:** Thota Sai Pujitha
**Track:** Data Analytics
**Internship period:** 5 November 2026 – 15 December 2026

This repository contains my project submissions for the AICTE Oasis Infobyte Internship Program (OIBSIP), Data Analytics track. Each project folder has a Jupyter notebook with full outputs, the dataset, exported charts, and its own README.

## Projects

| # | Level / Task | Project | What it covers | Folder |
|---|---|---|---|---|
| 1 | Level 1 · Task 1 | **EDA on Retail Sales** | Descriptive statistics, monthly/quarterly trends, demographics, product analysis, heatmaps, significance tests, recommendations | [DataAnalytics-L1-Task1-RetailSalesEDA](DataAnalytics-L1-Task1-RetailSalesEDA) |
| 2 | Level 1 · Task 2 | **Customer Segmentation (RFM + K-Means)** | RFM feature engineering, log transform and StandardScaler, Elbow Method and silhouette, K-Means, segment profiles, marketing playbook | [DataAnalytics-L1-Task2-CustomerSegmentation](DataAnalytics-L1-Task2-CustomerSegmentation) |
| 3 | Level 2 · Task 2 | **Wine Quality Prediction** | Binning rationale, class imbalance handling, stratified split, Random Forest vs SGD vs SVC, feature importance, comparison table | [DataAnalytics-L2-Task2-WineQualityPrediction](DataAnalytics-L2-Task2-WineQualityPrediction) |

## Highlights

- **Retail Sales EDA:** premium-priced items (300–500) are about 40% of transactions but about 88% of revenue. Gender and age differences in spend are **not** statistically significant.
- **Customer Segmentation:** four segments. *Champions* are about 16% of customers but generate about 65% of revenue.
- **Wine Quality:** Random Forest performs best (ROC-AUC 0.89, recall 73% on good wines). Alcohol, sulphates and volatile acidity are the main quality drivers.

## Tech stack

Python · pandas · NumPy · Matplotlib · Seaborn · SciPy · scikit-learn · Jupyter

## How to run

```bash
git clone https://github.com/Thota-SaiPujitha/OIBSIP.git
cd OIBSIP
pip install -r requirements.txt
jupyter notebook
```

Open any notebook from inside its project folder (the notebooks use relative `data/` and `outputs/` paths) and choose **Run All**.

## Repository structure

```
OIBSIP/
├── README.md
├── requirements.txt
├── DataAnalytics-L1-Task1-RetailSalesEDA/
│   ├── ThotaSaiPujitha_L1_Task1.ipynb
│   ├── README.md
│   ├── data/
│   └── outputs/
├── DataAnalytics-L1-Task2-CustomerSegmentation/
│   ├── ThotaSaiPujitha_L1_Task2.ipynb
│   ├── README.md
│   ├── data/
│   └── outputs/
└── DataAnalytics-L2-Task2-WineQualityPrediction/
    ├── ThotaSaiPujitha_L2_Task2.ipynb
    ├── README.md
    ├── data/
    └── outputs/
```

## Acknowledgements

Thanks to **Oasis Infobyte** for the internship opportunity. #oasisinfobyte
