**System:** Python 3 in Jupyter Notebook, with NumPy, Pandas, Matplotlib and SciPy (spearmanr, pearsonr, skew).

Dataset: UCI Student Performance (Portuguese course), 649 students.

**Steps:**
1. Loaded the CSV and kept the original unchanged in `original`. All changes were made on a copy, `df`.
2. Inspected the data: shape, data types, missing values, duplicates and outliers (IQR rule).
3. Prepared the data: kept the 6 columns needed for the research question and created 4 new columns (failures_group, G3_pass, high_absentee, studytime_label).
4. Calculated descriptive statistics for G3 overall and by school, failures, higher education and study time.
5. Compared groups and calculated Spearman correlations between study time and G3, and within each subgroup.
6. Made 5 figures: boxplots, histogram, scatter plot, grouped bars and a correlation heatmap.
7. Wrote 3 findings, the limitations and a recommendation. The data is observational, so no causal claims are made.
