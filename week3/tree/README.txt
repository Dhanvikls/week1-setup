WEEK 3 - TREE MODELS
====================

PROJECT OVERVIEW
----------------
This project uses the Titanic dataset to train and compare two machine
learning classification models:
1. Decision Tree Classifier
2. Random Forest Classifier

The goal is to predict whether a passenger survived the Titanic disaster
using passenger information.

DATASET
-------
File name: train.csv
Dataset: Titanic training dataset

Keep train.csv in the same folder as tree_models.ipynb.
The dataset should contain the target column 'Survived'.

LIBRARIES USED
--------------
- Pandas: Load and work with tabular data.
- NumPy: Perform numerical operations.
- Matplotlib: Create graphs.
- Seaborn: Create visualisations.
- Scikit-learn: Prepare data, train models and evaluate predictions.
- Jupyter: Run the notebook.

WORK PERFORMED
--------------
1. Loaded and explored the Titanic dataset.
2. Selected passenger features and the Survived target.
3. Split the data into training and testing sets.
4. Handled missing numerical and categorical values.
5. Converted categorical values into numerical features using One-Hot Encoding.
6. Trained a Decision Tree Classifier.
7. Trained a Random Forest Classifier.
8. Evaluated both models using:
   - Accuracy
   - Precision
   - Recall
   - F1-score
9. Compared the model scores using a table and bar chart.

HOW TO RUN
----------
1. Keep train.csv and tree_models.ipynb in the same folder.
2. Open a terminal in this folder.
3. Install the required libraries:

   pip install -r requirements.txt

4. Open tree_models.ipynb in VS Code or Jupyter Notebook.
5. Run the notebook cells from top to bottom.
6. Review the evaluation scores and comparison chart.

RESULTS
-------
The notebook displays the actual evaluation scores for both models.
Use those results to decide which model performed better on the test data.
Do not write assumed scores; report the values produced by your run.

CONCLUSION
----------
A Decision Tree makes predictions using one tree. A Random Forest combines
predictions from many decision trees. This project compares their
performance on the Titanic dataset using common classification metrics.