# Predicting Loan Payback

## Project overview

This Kaggle Playground Series exercise uses borrower and loan features to predict whether a loan is paid back.

## Objective

Predict the binary `loan_paid_back` target for the test rows and write predicted probabilities into the provided submission template.

## Competition

[Kaggle Playground Series — Season 5, Episode 11](https://www.kaggle.com/competitions/playground-series-s5e11).

## Dataset and reproducibility

The notebook reads `train.csv`, `test.csv`, and `sample_submission.csv` from the Kaggle competition input directory. The data files are not included in this repository. Download them from the competition page and run the notebook in a Kaggle environment, or adapt the input paths for a local environment.

The private and public scores below are the exact submission scores supplied for this project. They are leaderboard scores, not claims about rank.

## Technologies

Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn preprocessing utilities, and TensorFlow/Keras.

## Workflow used

1. Load the competition training, test, and sample-submission CSV files. Inspect sample rows, the target distribution, and missing-value counts.
2. Separate the identifier and remove it from the predictor matrices. Infer the target name from the submission template.
3. Fill numeric missing values with training-set medians. Fill missing categorical values by randomly sampling observed training categories.
4. Label-encode categorical columns using the combined train and test values, then standardize the feature matrices with `StandardScaler`.
5. Train a Keras feed-forward network with 20 and 10 ReLU units followed by a sigmoid output. Compile with Adam at 0.001, binary cross-entropy, and accuracy.
6. Use a 15% validation split, up to 20 epochs, batch size 1024, and early stopping on validation loss with patience 2 and best-weight restoration. Plot loss and accuracy histories.
7. Predict test probabilities and save the completed submission CSV.

## Model and results

The model is a three-layer dense neural network for binary classification. The notebook uses no separate feature selection or hyperparameter search.

- Private score: **0.91188**
- Public score: **0.91163**

## What I learned

This exercise practices preparing mixed numeric and categorical data, scaling features consistently, building a probability-output neural network, monitoring validation behavior, and preparing a competition submission. Categorical missing values are sampled randomly in this notebook, so results may vary between runs unless the random process is controlled.

## Links

- [Competition](https://www.kaggle.com/competitions/playground-series-s5e11)
- [Submitted Kaggle notebook](https://www.kaggle.com/code/louisricky/notebook9d5269ee1c?scriptVersionId=388446311)