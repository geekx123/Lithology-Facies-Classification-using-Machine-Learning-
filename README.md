# Lithology Facies Classification / Formation Evaluation using Machine Learning

This project performs lithology facies classification using traditional geophysical well logs and supervised machine learning. The workflow follows a complete formation evaluation pipeline, including preprocessing, log QC, facies mapping, exploratory analysis, model building, and final facies prediction for unseen wells.

The implementation is entirely inside the notebook FormationEvaluation.ipynb.

## 🔍 Project Workflow
1. Data Loading

The notebook loads three datasets (semicolon-separated):

train.csv – with lithology labels

test.csv

hidden_test.csv

These files contain standard well-log curves as well as spatial coordinates.

## 🛠️ Preprocessing & Cleaning
Column Renaming

Lithology label columns are renamed for consistency

Confidence columns are cleaned and standardized

Lithology Code Mapping

Numeric lithology codes from the dataset are mapped to descriptive lithology names, enabling clearer geological interpretation.

Example mappings include:

Sandstone

Shale

Limestone

Dolomite

Coal

Marl

Siltstone
(Exact mapping taken from the notebook.)

## 🌍 Well Coordinate Extraction

From columns X_LOC, Y_LOC, and Z_LOC:

Mean coordinates per well are computed

Coordinates are reattached to the main data for use as spatial features

Useful for detecting structural/geographic trends in facies distribution

## 📊 Exploratory Analysis

The notebook visualizes:

Lithology facies distribution using bar charts

Frequency of each facies in the training dataset

Basic log statistics and counts

This helps evaluate class imbalance and geological variability.

## 🧪 Feature Engineering

The notebook prepares:

Cleaned well-log values

Encoded lithology labels

Spatial features

Normalized numerical logs (if applied)

These features are used directly for ML model training.

## 🤖 Machine Learning Models

The notebook trains traditional ML algorithms (as used in your code), such as:

Random Forest Classifier

Gradient Boosting Models

Logistic Regression

Other Scikit-Learn models tested in the notebook

Evaluation metrics computed:

Accuracy

Confusion Matrix

Facies distribution comparisons

Models are then used to predict facies for both test datasets.

## 📈 Model Predictions

The notebook generates:

Facies predictions for test.csv

Facies predictions for hidden_test.csv

Outputs are exported as CSV files for submission or further interpretation.
