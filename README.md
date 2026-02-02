# Titanic Survival Prediction

This project builds an end-to-end machine learning pipeline to predict passenger survival aboard the RMS Titanic using the classic Kaggle Titanic dataset.  
It covers the full workflow from exploratory data analysis (EDA) and data preprocessing to model training, optimization, and evaluation.

The goal is to demonstrate practical data science skills on structured tabular data, including feature engineering, scaling, encoding, and model persistence.

---

## Problem Context

The RMS Titanic sank in 1912 after colliding with an iceberg, resulting in the loss of over 1,500 lives.  
Using passenger data such as age, sex, ticket class, and fare, this project aims to predict whether a passenger survived the disaster.

---

## Repository Structure

```

├── train.csv                 # Training dataset
├── test.csv                  # Test dataset
├── gender_submission.csv     # Kaggle baseline submission
│
├── titanicEda.ipynb          # Exploratory Data Analysis
├── DataPreprocessing.ipynb   # Data cleaning, encoding, scaling
├── model.ipynb               # Model training, tuning, evaluation
│
├── scaled_train.csv          # Scaled training data
├── scaled_test.csv           # Scaled test data
│
├── encoder.pkl               # Saved categorical encoder
├── scaler.pkl                # Saved feature scaler
├── titanic_model.pkl         # Trained machine learning model
│
├── submission.csv            # Final prediction output
└── README.md                 # Project documentation

```

---

## Exploratory Data Analysis (EDA)

Key EDA steps include:

- Dataset structure inspection using `.info()` and `.describe()`
- Missing value analysis
- Distribution analysis of numerical features
- Survival analysis by gender, passenger class, and age groups
- Feature correlation exploration

EDA insights informed preprocessing and feature selection decisions.

---

## Data Preprocessing and Feature Engineering

The preprocessing pipeline includes:

- Handling missing values
- Encoding categorical variables
- Feature scaling for numerical columns
- Preparing training and test datasets for modeling
- Saving preprocessing artifacts (encoders and scalers) for reuse

This ensures consistency between training and inference.

---

## Model Development

- Supervised classification model trained on preprocessed data
- Model optimization and evaluation performed in `model.ipynb`
- Predictions generated for the test dataset
- Final model and preprocessing objects saved as `.pkl` files

---

## Evaluation and Results

- Model performance evaluated using standard classification metrics
- Predictions exported in Kaggle-compatible submission format
- Results demonstrate effective baseline performance on the dataset

Exact metrics can be added or expanded depending on competition context.

---

## Tools and Technologies

- Python
- pandas, numpy
- scikit-learn
- matplotlib, seaborn
- Jupyter Notebooks

---

## Key Takeaways

- Demonstrates a complete machine learning workflow on real-world tabular data
- Emphasizes reproducibility through saved preprocessing and model artifacts
- Highlights the importance of EDA-driven feature engineering

---

## Credits

- Dataset: Kaggle Titanic – Machine Learning from Disaster
- Project inspired by best practices in applied machine learning and Kaggle competitions

---

## Next Steps

- Experiment with alternative models (Random Forest, Gradient Boosting, XGBoost)
- Perform hyperparameter tuning
- Add cross-validation
- Improve feature engineering (family size, titles, ticket grouping)

---

Feel free to explore the notebooks, review the pipeline, or build upon this project.

---
