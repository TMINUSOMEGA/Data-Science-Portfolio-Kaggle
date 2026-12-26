# F1 Pit-Stop Prediction

## Project overview

This Kaggle Playground Series exercise works with Formula 1 race data and predicts the competition’s numeric `PitNextLap` target, which is associated with pit-stop prediction.

## Objective

Estimate `PitNextLap` for the test records and place the predictions into the competition’s sample-submission format.

## Competition

[Kaggle Playground Series — Season 6, Episode 5](https://www.kaggle.com/competitions/playground-series-s6e5).

## Dataset and reproducibility

The notebook reads `train.csv`, `test.csv`, and `sample_submission.csv` from the Kaggle competition input directory. The data files are not included in this repository. Download them from the competition page and run the notebook in a Kaggle environment, or adapt the input paths for a local environment.

The private and public scores below are the exact submission scores supplied for this project. They are leaderboard scores, not claims about rank.

## Technologies

Python, NumPy, pandas, Matplotlib, Seaborn, scikit-learn preprocessing utilities, and TensorFlow/Keras.

## Workflow used

1. Load `train.csv`, `test.csv`, and `sample_submission.csv`. Inspect example rows, the target distribution, a target histogram, and missing-value counts.
2. Get the identifier and target names from the sample-submission columns, then remove the identifier from the train and test predictors.
3. Fill numeric missing values with training medians and categorical missing values with a `Missing` label.
4. Label-encode categorical fields using combined train and test values. Standardize the feature matrices with `StandardScaler`.
5. Train a Keras dense network with 20 and 10 ReLU units and one linear output. Use Adam at 0.001 and mean absolute error loss.
6. Fit with a 15% validation split, up to 20 epochs, batch size 1024, and early stopping on validation loss with patience 2 and best-weight restoration. Plot training and validation loss.
7. Predict the test target and write the values to `submission.csv`.

## Model and results

The notebook treats `PitNextLap` as a numeric regression target. Its model is a three-layer dense network with a linear output and MAE training loss.

- Private score: **0.76087**
- Public score: **0.76318**

These are the supplied competition submission scores, not the notebook’s validation MAE.

## What I learned

This project practices reading competition schemas from a sample-submission file, preparing mixed feature types, scaling model inputs, and training a neural regression model with validation-based early stopping. The target name and model loss are reported as they appear in the notebook.

## Links

- [Competition](https://www.kaggle.com/competitions/playground-series-s6e5)
- [Submitted Kaggle notebook](https://www.kaggle.com/code/louisricky/notebook407cf5b358?scriptVersionId=388450198)