# DA5401 Assignment 7: Multi-Class Model Selection

Name: Mahendra Kurup

Roll no.: ME22B227

---

## Overview

This project addresses the challenge of multi-class model selection for classifying land cover types from the **UCI Landsat Satellite dataset**. The primary objective is to move beyond simple accuracy metrics and perform a robust comparative analysis of various classifiers using **Receiver Operating Characteristic (ROC)** curves and **Precision-Recall Curves (PRC)**, adapted for a multi-class setting.

The notebook explores a diverse set of models, from simple baselines to ensemble methods, to determine the best-performing classifier. The analysis focuses on interpreting the full behavior of the curves, which reveals how models perform across different decision thresholds.

## Approach

1.  **Data Preparation**: The Landsat Satellite dataset is loaded and prepared for training.
2.  **Model Training**: A comprehensive suite of classifiers is trained on the data, including:
    * XGBoost
    * Random Forest
    * K-Nearest Neighbors (KNN)
    * Support Vector Machine (SVM)
    * Logistic Regression
    * Naive Bayes
    * Decision Tree
    * A Dummy (Prior) classifier to serve as a baseline.
3.  **Evaluation & Visualization**: Model performance is evaluated using:
    * **Weighted-Averaged ROC Curves** to assess overall class separability.
    * **Macro-Averaged Precision-Recall Curves** to analyze the trade-off between precision and recall.
4.  **Analysis & Recommendation**: The visualizations are analyzed to compare model rankings, understand performance trade-offs, and provide a final recommendation for the most suitable model for this classification task.

## Requirements

To install the necessary Python libraries, run the following command:

```bash
pip install -r requirements.txt
```