# Project-

System: Python 3 in Jupyter Notebook, with NumPy, Pandas, Matplotlib and SciPy (spearmanr, pearsonr, skew).

Dataset: UCI Student Performance (Portuguese course), 649 students.

Steps:

Loaded the CSV and kept the original unchanged in original. All changes were made on a copy, df.
Inspected the data: shape, data types, missing values, duplicates and outliers (IQR rule).
Prepared the data: kept the 6 columns needed for the research question and created 4 new columns (failures_group, G3_pass, high_absentee, studytime_label).
Calculated descriptive statistics for G3 overall and by school, failures, higher education and study time.
Compared groups and calculated Spearman correlations between study time and G3, and within each subgroup.
Made 5 figures: boxplots, histogram, scatter plot, grouped bars and a correlation heatmap.
Wrote 3 findings, the limitations and a recommendation. The data is observational, so no causal claims are made.
