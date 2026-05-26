# Taller Alvarez Completed - PySpark Banking Classification Workshop

## Overview

This repository contains the completed version of **Taller Alvarez**, using **Taller Corredor** as a structural reference. The notebook is written in English and implements a full high-volume data processing and machine learning workflow with PySpark for the Portuguese Bank Marketing dataset.

The main objective is to predict whether a bank client will subscribe to a term deposit product (`y = yes`) based on demographic, financial, contact, and campaign-related variables.

## Files

| File | Description |
|---|---|
| `Taller_Alvarez_Completed_English.ipynb` | Completed notebook with additional sections, visual analysis, preprocessing, model training, and evaluation. |
| `README_Taller_Alvarez_Completed.md` | Summary of the completed workflow, execution instructions, and main improvements. |

## Main Improvements Added

The original Alvarez notebook already included data loading, schema review, exploratory analysis, cleaning, balancing, and feature assembly. The completed version adds the missing sections from the Corredor-style workflow and improves the analysis with more graphs.

### Added or strengthened sections

1. **Extended exploratory analysis**
   - Subscription rate by age group.
   - Subscription rate by campaign month.
   - Subscription rate by previous campaign outcome.
   - Heatmap of subscription rate by contact method and month.
   - Numerical variable distributions by target class.

2. **Data quality visualization**
   - Missing value summary table.
   - Missing value bar chart by column.

3. **Class balance visualization**
   - Before-and-after oversampling comparison.

4. **Corrected feature engineering pipeline**
   - Clean `StringIndexer` + `OneHotEncoder` workflow.
   - Target encoding with `StringIndexer`.
   - `VectorAssembler` without duplicated stages.
   - Final modeling dataset stored as Parquet.

5. **Model building**
   - Logistic Regression.
   - Decision Tree.
   - Random Forest.
   - Gradient-Boosted Trees.

6. **Model evaluation**
   - Accuracy.
   - Weighted precision.
   - Weighted recall.
   - F1-score.
   - AUROC.
   - AUPR.
   - Positive-class precision.
   - Positive-class recall.
   - Specificity.
   - Confusion matrices.
   - ROC curves.
   - Precision-Recall curves.
   - Comparative metric chart.
   - Random Forest feature importance chart.

## Notebook Structure

The completed notebook is organized into the following phases:

1. Data loading and Spark session setup.
2. Dataset variable description and schema review.
3. Exploratory data analysis.
4. Extended exploratory visual analysis.
5. Data quality assessment.
6. Data preparation and anomaly handling.
7. Data cleaning.
8. Class balancing.
9. Feature encoding and final modeling dataset creation.
10. Model building.
11. Model evaluation and interpretation.
12. Conclusions and recommended next steps.

## Execution Notes

The notebook keeps the original Spark-oriented environment style. To run it successfully, make sure that:

- PySpark is installed and configured.
- Java is available and `JAVA_HOME` is correctly defined.
- The banking dataset exists in the expected path used by the notebook.
- The Spark master address is reachable from the execution environment.
- Required Python libraries are installed: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `findspark`, and `pyspark`.

If the original cluster address or dataset path is different in your environment, update the Spark session and `.load()` path before executing the notebook.

## Analytical Focus

The dataset is highly imbalanced: most clients did not subscribe to the term deposit. For that reason, model evaluation should not depend only on accuracy. The most important metrics are F1-score, AUROC, AUPR, and positive-class recall.

The notebook also highlights that `duration` is a powerful predictive variable but may introduce data leakage if the business objective is to predict subscription before calling the client. A recommended extension is to train a second version of the model without `duration`.

## Recommended Next Steps

1. Run cross-validation and hyperparameter tuning for Random Forest and Gradient-Boosted Trees.
2. Compare oversampling with class weighting or undersampling.
3. Build an alternative pre-call model excluding `duration`.
4. Evaluate the business cost of false positives and false negatives.
5. Export the best model and preprocessing pipeline for batch scoring or deployment.
