WEEK 2 - EXPLORATORY DATA ANALYSIS (EDA)

PROJECT OVERVIEW
This project explores the Titanic passenger dataset using Python.
The goal is to understand the data, find patterns and create visualisations.

DATASET
File name: train_test_smg.csv
Dataset: Titanic passenger data

Keep train_test_smg.csv in the same folder as eda.ipynb.

LIBRARIES USED

- Pandas: To load and work with the dataset.
- NumPy: For numerical operations.
- Matplotlib: To create graphs.
- Seaborn: To create statistical visualisations.

WORK PERFORMED
--------------
1. Loaded the Titanic dataset.
2. Checked the number of rows and columns.
3. Viewed column names and data types.
4. Checked missing values and duplicate rows.
5. Generated six visualisations:
   - Survival count plot.
   - Gender versus survival count plot.
   - Passenger class count plot.
   - Age distribution histogram.
   - Fare box plot.
   - Correlation heatmap.
6. Added observations to explain the charts.

HOW TO RUN
----------
1. Keep eda.ipynb and train_test_smg.csv in the same folder.
2. Install the required libraries:

   pip install pandas numpy matplotlib seaborn jupyter

3. Open eda.ipynb in Jupyter Notebook or VS Code.
4. Run the notebook cells from top to bottom.
5. Write your observations below each chart based on the output.

IMPORTANT NOTE
--------------
If the dataset combines training and test data, rows with missing
Survived values are excluded from survival-based visualisations.
The notebook checks for the required columns before creating each chart.

CONCLUSION
----------
Exploratory Data Analysis helps us understand a dataset before building
a machine learning model. Charts and summary statistics help identify
patterns, distributions, missing values and relationships between
numerical columns.