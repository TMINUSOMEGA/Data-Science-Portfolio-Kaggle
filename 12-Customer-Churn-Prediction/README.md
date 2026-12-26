# Predict Customer Churn

## Project overview

This Kaggle Playground Series exercise uses customer records to predict whether a customer will churn.

## Objective

Predict the binary `Churn` target for the competition test data and generate probabilities in the provided submission format.

## Competition

[Kaggle Playground Series — Season 6, Episode 3](https://www.kaggle.com/competitions/playground-series-s6e3).

## Dataset and reproducibility

The notebook reads `train.csv`, `test.csv`, and `sample_submission.csv` from the Kaggle competition input directory. The data files are not included in this repository. Download them from the competition page and run the notebook in a Kaggle environment, or adapt the input paths for a local environment.

The private and public scores below are the exact submission scores supplied for this project. They are leaderboard scores, not claims about rank.

## Technologies

Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn preprocessing utilities, and TensorFlow/Keras.

## Workflow used

1. Load training, test, and sample-submission data. Inspect sample rows, the `Churn` class counts, and missing-value totals.
2. Read the identifier and target names from the sample submission and drop the identifier from the features.
3. Fill numeric missing values with medians calculated from training data. Fill missing categorical values by randomly choosing among observed training categories.
4. Encode categorical predictors and, if needed, encode the target labels. Standardize the train and test feature matrices with `StandardScaler`.
5. Train a Keras dense network with 20 and 10 ReLU hidden units and a sigmoid output. Compile with Adam at 0.001, binary cross-entropy, and accuracy.
6. Fit with a 15% validation split, up to 20 epochs, batch size 1024, and early stopping on validation loss with patience 2 and best-weight restoration. Plot loss and accuracy histories.
7. Predict test probabilities and save them in `submission.csv`.

## Model and results

The notebook uses a three-layer dense neural network for binary classification.

- Private score: **0.90948**
- Public score: **0.90837**

These are the supplied competition submission scores. The notebook’s saved training history is a separate validation result.

## What I learned

This exercise practices class-balance inspection, mixed-type feature preparation, target encoding, standardization, and probability prediction with a neural classifier. The notebook’s random categorical imputation can produce different prepared data between runs.

## Links

- [Competition](https://www.kaggle.com/competitions/playground-series-s6e3)
- [Submitted Kaggle notebook](https://www.kaggle.com/code/louisricky/notebookd0f20a8fd1?scriptVersionId=388453345)