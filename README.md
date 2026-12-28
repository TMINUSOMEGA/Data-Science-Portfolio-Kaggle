# Data Science & Machine Learning Portfolio

A collection of practical projects built while learning and developing skills in **Python, data analysis, machine learning, and deep learning**. This portfolio includes classification, regression, Kaggle competition experiments, and computer-vision projects using image data.

Each project has its own folder with the relevant notebook and, where available, a README describing the objective, dataset, workflow, and results.

## Project Directory

| # | Project | Main Focus |
|---:|---|---|
| 01 | [Credit Card Fraud Detection](01-Credit-Card-Fraud-Detection/) | Classification |
| 02 | [Employee Attrition Prediction](02-Employee-Attrition-Prediction/) | Classification |
| 03 | [Spaceship Titanic](03-Spaceship-Titanic/) | Classification |
| 04 | [Blueberry Yield Prediction](04-Blueberry-Yield-Prediction/) | Regression |
| 05 | [Backpack Price Prediction](05-Backpack-Price-Prediction/) | Regression |
| 06 | [Diabetes Prediction](06-Diabetes-Prediction/) | Classification |
| 07 | [Bank Customer Churn Prediction](07-Bank-Customer-Churn-Prediction/) | Classification |
| 08 | [Airline Passenger Satisfaction](08-Airline-Passenger-Satisfaction/) | Classification |
| 09 | [Employee Attrition Prediction — Playground S6E12](09-Employee-Attrition-Playground-S6E12/) | Classification |
| 10 | [Predicting Loan Payback](10-Predicting-Loan-Payback/) | Classification |
| 11 | [F1 Pit-Stop Prediction](11-F1-Pit-Stop-Prediction/) | Regression |
| 12 | [Customer Churn Prediction](12-Customer-Churn-Prediction/) | Classification |
| 13 | [Backpack Prediction Challenge](13-Backpack-Prediction-Challenge/) | Regression |
| 14 | [Butterfly Image Classification](14-Butterfly-Image-Classification/) | Computer Vision · CNN |
| 15 | [Bone Break Classification](15-Bone-Break-Classification/) | Computer Vision · CNN |

## Kaggle Playground Series Results

The following projects were developed for Kaggle Playground Series competitions. Scores are shown as **private / public** submission scores recorded for the respective competitions. They are included for reference and are not claims about leaderboard rank.

| Project | Approach | Private / Public Score | Resources |
|---|---|---:|---|
| [Predicting Loan Payback](10-Predicting-Loan-Payback/) | Scaled Keras dense classifier predicting `loan_paid_back`, with imputation and early stopping. | **0.91188 / 0.91163** | [Competition](https://www.kaggle.com/competitions/playground-series-s5e11) · [Kaggle Notebook](https://www.kaggle.com/code/louisricky/notebook9d5269ee1c?scriptVersionId=388446311) |
| [F1 Pit-Stop Prediction](11-F1-Pit-Stop-Prediction/) | Keras dense regressor predicting `PitNextLap`, with categorical encoding, scaling, and early stopping. | **0.76087 / 0.76318** | [Competition](https://www.kaggle.com/competitions/playground-series-s6e5) · [Kaggle Notebook](https://www.kaggle.com/code/louisricky/notebook407cf5b358?scriptVersionId=388450198) |
| [Customer Churn Prediction](12-Customer-Churn-Prediction/) | Keras dense classifier predicting the binary `Churn` target after mixed-feature preprocessing. | **0.90948 / 0.90837** | [Competition](https://www.kaggle.com/competitions/playground-series-s6e3) · [Kaggle Notebook](https://www.kaggle.com/code/louisricky/notebookd0f20a8fd1?scriptVersionId=388453345) |
| [Backpack Prediction Challenge](13-Backpack-Prediction-Challenge/) | Keras dense regressor predicting backpack `Price`, using encoded and scaled features with MAE loss. | **39.19398 / 39.40059** | [Competition](https://www.kaggle.com/competitions/playground-series-s5e2) · [Kaggle Notebook](https://www.kaggle.com/code/louisricky/notebook70453c2317?scriptVersionId=388456823) |

## Computer Vision Projects

These projects explore image classification with convolutional neural networks (CNNs):

- **[Butterfly Image Classification](14-Butterfly-Image-Classification/)** — a CNN workflow using TensorFlow/Keras, image preprocessing, a training/validation split, early stopping, and multi-class predictions.
- **[Bone Break Classification](15-Bone-Break-Classification/)** — a 10-class X-ray image-classification experiment. The baseline recorded **22.86% test accuracy** on 140 test images. This result is documented honestly as a limited baseline, not as a medical diagnostic capability.

> **Medical-use notice:** The bone-break project is strictly an educational experiment. It is not a medical device and must not be used for diagnosis or medical decisions.

## Technologies & Tools

- **Languages:** Python
- **Data handling:** NumPy, Pandas
- **Visualization:** Matplotlib, Seaborn
- **Machine learning:** Scikit-learn
- **Deep learning:** TensorFlow, Keras
- **Development:** Jupyter Notebook, Kaggle
- **Version control:** Git, GitHub

## Skills Practiced

- Data inspection, cleaning, and preprocessing
- Exploratory data analysis (EDA)
- Data visualization and interpretation
- Feature engineering and categorical encoding
- Classification and regression
- Neural networks and CNN-based image classification
- Model training, validation, and evaluation
- Handling class imbalance and missing values
- Early stopping and basic model tuning
- Generating Kaggle competition submissions

## About This Portfolio

This repository documents my ongoing learning through hands-on data science and machine-learning projects. The projects range from traditional tabular-data models to deep-learning experiments with image data.

I aim to keep improving the quality of my workflows, evaluation methods, and explanations as I take on more challenging projects. Results are presented as recorded, including experiments where model performance is limited.

---

**Thanks for visiting!**
