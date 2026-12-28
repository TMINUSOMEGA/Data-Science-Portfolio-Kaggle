# Bone Break Classification

A convolutional neural network (CNN) image-classification experiment using X-ray images to classify 10 bone-fracture categories.

## Dataset

[Bone Break Classification Image Dataset](https://www.kaggle.com/datasets/pkdarabi/bone-break-classification-image-dataset)

## Workflow

- Explore the image dataset and class distribution.
- Prepare training, validation, and test data.
- Resize images to 128 × 128 pixels and normalize pixel values.
- Train a CNN with class weighting and early stopping.
- Evaluate the model using accuracy, a classification report, and a confusion matrix.

## Dataset Summary

- Images: 1,129
- Classes: 10
- Training images: 989
- Test images: 140

## Result

- Recorded test accuracy: **22.86%**

The result is limited and indicates that this baseline model has difficulty distinguishing the fracture categories. It is documented as an experimental result, not as a successful diagnostic system.

## Important Disclaimer

This project is for educational machine-learning practice only. It is **not** a medical device and must not be used to diagnose fractures or make medical decisions.
