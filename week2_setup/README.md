# Week 2 – Feature Engineering

## Project Overview
This project focuses on creating new features from the Titanic dataset and measuring their impact on Machine Learning model performance.

## Dataset
Titanic Passenger Dataset.

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## Features Created

1. **FamilySize:** Calculates the total number of family members travelling with a passenger.
2. **IsAlone:** Identifies whether a passenger travelled alone.
3. **FarePerPerson:** Calculates the fare per family member.
4. **Title:** Extracts passenger titles such as Mr, Mrs and Miss from names.
5. **Deck:** Extracts deck information from the cabin number.

## Steps Performed

1. Loaded and explored the dataset.
2. Created five new features.
3. Prepared the data for Machine Learning.
4. Trained a Random Forest model using original features.
5. Trained another model using engineered features.
6. Compared model accuracy.

## Objective
To understand how feature engineering can improve Machine Learning model performance.

## How to Run

1. Install the required libraries using:

   `pip install -r requirements.txt`

2. Open `feature_engineering.ipynb`.
3. Run all notebook cells.
4. Observe the model comparison results.

## Conclusion
This project demonstrates how new features can be created from existing data and how their impact can be measured using Machine Learning.