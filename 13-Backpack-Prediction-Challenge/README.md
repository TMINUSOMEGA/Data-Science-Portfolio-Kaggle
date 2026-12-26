# Backpack Prediction Challenge

## Project overview

This regression exercise uses backpack product attributes to predict the target `Price` in the Kaggle Playground Series competition.

## Objective

Estimate backpack prices for the test records and create a submission file using the sample-submission structure.

## Competition

[Kaggle Playground Series — Season 5, Episode 2](https://www.kaggle.com/competitions/playground-series-s5e2).

## Dataset and reproducibility

The notebook reads `train.csv`, `test.csv`, and `sample_submission.csv` from the Kaggle competition input directory. The data files are not included in this repository. Download them from the competition page and run the notebook in a Kaggle environment, or adapt the input paths for a local environment.

The private and public scores below are the exact submission scores supplied for this project. They are leaderboard scores, not claims about rank.

## Technologies

Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn preprocessing utilities, and TensorFlow/Keras.

## Workflow used

1. Load training, test, and sample-submission CSV files. The notebook also loads `training_extra.csv`, but that dataframe is not used later in feature preparation or model fitting.
2. Inspect example rows, the price distribution, and missing values. Derive the identifier and target columns from the sample submission.
3. Remove the identifier from the predictor tables. Fill numeric missing values with training medians and categorical missing values with `Missing`.
4. Label-encode categorical columns using values from both train and test, then standardize features with `StandardScaler`.
5. Train a Keras dense network with 20 and 10 ReLU hidden units and one linear output. Compile with Adam at 0.001 and mean absolute error loss.
6. Fit with a 15% validation split, up to 20 epochs, batch size 1024, and early stopping on validation loss with patience 2 and best-weight restoration. Plot training and validation loss.
7. Predict prices for the test set and save the results in `submission.csv`.

## Model and results

The notebook uses a three-layer dense neural network for regression. Its output layer is linear and its training loss is MAE.

- Private score: **39.19398**
- Public score: **39.40059**

These are the supplied competition submission scores, not the notebook’s validation loss.

## What I learned

This exercise practices preparing product attributes for regression, encoding categorical values, scaling numeric inputs, training a neural regressor, and writing a Kaggle submission. It also shows why loaded data should be traced through the rest of a notebook: `training_extra.csv` is loaded but not incorporated into the model workflow.

## Links

- [Competition](https://www.kaggle.com/competitions/playground-series-s5e2)
- [Submitted Kaggle notebook](https://www.kaggle.com/code/louisricky/notebook70453c2317?scriptVersionId=388456823)