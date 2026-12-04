# Wine Quality Prediction: Random Forest vs SGD vs SVC

**OIBSIP · Data Analytics · Level 2, Task 2** · Thota Sai Pujitha

## Objective
Predict whether a red wine is **good quality** from 11 physicochemical measurements, and compare **Random Forest**, **SGD Classifier** and **SVC**.

## Dataset
[Wine Quality: Red](https://archive.ics.uci.edu/dataset/186/wine+quality) (UCI; Cortez et al., 2009): 1,599 red *vinho verde* samples with a quality score from 0 to 10. The file is included at `data/winequality-red.csv`.

## Approach
1. **Data quality:** no missing values. **240 duplicate rows removed** so the same wine cannot appear in both the training and test sets (1,359 unique wines remain).
2. **EDA:** distributions, correlation matrix, and the top features plotted against quality.
3. **Binning rationale:** scores 3, 4 and 8 have too few wines for six classes. Binary **Good (≥ 7) vs Not Good (≤ 6)** matches the business question "is this batch premium?". A 3-class alternative was also tested (Section 11) and reached only about 60% accuracy, because wines scored 5 and 6 are chemically very similar.
4. **Class imbalance:** only 13.5% of wines are Good, so an "always Not Good" model would be 86.5% accurate and useless. Handled with a **stratified split**, **stratified 5-fold CV**, **`class_weight="balanced"`**, and minority-focused metrics (recall, F1, PR-AUC).
5. **Models:** each model is tuned with GridSearchCV (scoring = F1 on the Good class). SGD and SVC run inside `StandardScaler` pipelines.
6. **Evaluation:** classification reports, confusion matrices, ROC and precision-recall curves, and a comparison table.
7. **Feature importance:** Random Forest impurity importance plus permutation importance for all three models.

## Results (test set, 272 wines)
| Model | CV F1 (Good) | Accuracy | Balanced acc. | Precision (Good) | Recall (Good) | F1 (Good) | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|---|---|
| **Random Forest** | **0.530** | **0.849** | **0.799** | **0.466** | 0.730 | **0.568** | **0.887** | **0.577** |
| SGD Classifier | 0.499 | 0.776 | 0.791 | 0.357 | **0.811** | 0.496 | 0.880 | 0.537 |
| SVC (RBF) | 0.517 | 0.805 | 0.796 | 0.392 | 0.784 | 0.523 | 0.882 | 0.575 |
| Baseline (always Not Good) | – | 0.865 | 0.500 | 0 | 0 | 0 | 0.500 | 0.136 |

**Conclusion:** Random Forest is the best overall model. SVC is a close second. SGD catches the most good wines but raises the most false alarms, and it is the fastest to train. **Alcohol, sulphates and volatile acidity** are the strongest drivers of quality in all three models.

## Visuals
| | |
|---|---|
| ![Model comparison](outputs/06_model_comparison.png) | ![ROC/PR](outputs/05_roc_pr_curves.png) |
| ![Confusion matrices](outputs/04_confusion_matrices.png) | ![Feature importance](outputs/07_feature_importance.png) |

All charts are in [`outputs/`](outputs). The comparison table is also saved as `outputs/model_comparison.csv`.

## How to run
```bash
pip install -r ../requirements.txt
jupyter notebook ThotaSaiPujitha_L2_Task2.ipynb
```
The full notebook runs in under a minute on a laptop.

## Tools
Python, pandas, NumPy, Matplotlib, Seaborn, scikit-learn (RandomForestClassifier, SGDClassifier, SVC, GridSearchCV, StratifiedKFold, permutation_importance)
