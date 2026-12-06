# COS10022 Introduction to Data Science

**Author:** Tousif Akhand, ICT Student – Software Technology, Swinburne University of Technology Sarawak

KNIME workflows from COS10022 covering data preparation, classification, clustering and regression on real datasets.

---

## Workflows

### Assignment 1 – heart failure classification (`COS10022_A1_Workflow_TousifAkhand.knwf`)

A 79-node workflow that predicts death events from the heart failure clinical records dataset. To begin with, it prepares and explores the data; furthermore, it trains and compares Logistic Regression, Random Forest and Naive Bayes models. Each model is checked with X-Partitioner cross-validation, a feature selection loop narrows down the most useful columns and the results are compared with Scorer nodes and ROC curves.

### Assignment 2 – customer clustering and regression (`COS10022_A2_Workflow_TousifAkhand.knwf`)

A 65-node workflow on the Mall Customers dataset. It cleans the data, removes numeric outliers and explores it with box plots and a scatter plot matrix. It then groups customers with k-Means and Hierarchical Clustering, checked with the Silhouette coefficient. Moreover, it compares Linear Regression, Random Forest Regression and Gradient Boosted Trees Regression with the Numeric Scorer.

### Heart Failure Prediction Workflow

A separate 61-node classification workflow on the same heart failure dataset.

### Weekly practice

| Workflow | What it covers |
|---|---|
| `Assignment211.knwf` | data exploration, preprocessing, missing values, correlation and joins (28 nodes) |
| `KNIME_project1.knwf` | Linear Regression, Decision Tree, Naive Bayes, k-Means and Association Rule Learner (31 nodes) |
| `Week9_practice.knwf` | Linear Regression and line plots on the iris and sales data (32 nodes) |

The `screenshots/` folder shows workflow results for the weekly tasks, including models trained with 70-30, 80-20 and 90-10 train-test splits, line plots of the predictions and pie and bar charts.

## Data

| File | Used by |
|---|---|
| `heart_failure_clinical_records_dataset.csv` | Assignment 1 and the Heart Failure Prediction Workflow |
| `Mall_Customers.csv`, `Mall_Customers_New.csv` | Assignment 2 |
| `iris.data` | Week 9 practice |
| `diabetes-1.csv` | weekly classification practice |

## Tech used

KNIME Analytics Platform · CSV data · classification, clustering and regression nodes · cross-validation and model scoring

## Languages

The workflows were built in KNIME, a visual tool where nodes are connected instead of writing code, so this repository has no programming language. The language bar on GitHub therefore shows CSV, the format of the datasets in `data/`.

## How to run

1. Install [KNIME Analytics Platform](https://www.knime.com/downloads).
2. Choose **File → Import KNIME Workflow** and select a `.knwf` file from `workflows/`.
3. Open the CSV Reader node and point it to the matching file in `data/`, because the workflows were saved with paths from my own computer.
4. Run the workflow with **Execute All**.

## Folder structure

```
workflows/     exported KNIME workflows (.knwf)
data/          datasets used by the workflows
screenshots/   results from the weekly tasks
```

## What I learned

To begin with, building these workflows taught me that most of the work in data science happens before any model is trained: cleaning values, handling outliers and choosing the right columns. Furthermore, comparing several models on the same data with cross-validation showed me why a single accuracy figure is not enough to choose a model. Moreover, the clustering work taught me to check results with a measure such as the Silhouette coefficient instead of trusting the groups by eye.

## Limitations

- The datasets for `KNIME_project1`, `Assignment211` and the sales part of `Week9_practice` are not included, so those workflows will not run fully without them.
- KNIME stores absolute file paths, so each reader node must be pointed to the `data/` folder after import.
- The written assignment reports are not included; this repository holds the workflows only.
