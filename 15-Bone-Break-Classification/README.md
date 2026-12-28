# Bone Break Classification

A computer vision project that uses a convolutional neural network (CNN) to classify X-ray images into 10 bone-fracture categories. The project explores an end-to-end image-classification workflow, from dataset inspection and preprocessing to model training and evaluation.

> **Important:** This is an educational machine-learning experiment only. It is not a medical device and must not be used to diagnose fractures or guide medical decisions.

## Dataset

**Source:** [Bone Break Classification Image Dataset on Kaggle](https://www.kaggle.com/datasets/pkdarabi/bone-break-classification-image-dataset)

| Dataset detail | Value |
|---|---:|
| Total images | 1,129 |
| Number of classes | 10 |
| Training images | 989 |
| Test images | 140 |
| Image input size | 128 × 128 pixels |

The dataset contains the following fracture categories:

- Avulsion fracture
- Comminuted fracture
- Fracture Dislocation
- Greenstick fracture
- Hairline Fracture
- Impacted fracture
- Longitudinal fracture
- Oblique fracture
- Pathological fracture
- Spiral Fracture

## Project Workflow

1. Inspect the dataset structure and review the distribution of images across classes.
2. Load the X-ray images and prepare the training, validation, and test data.
3. Resize images to **128 × 128** pixels and normalize pixel values.
4. Train a CNN classifier using class weights to help account for differences in class frequencies.
5. Apply early stopping to monitor validation loss and restore the best-performing model weights.
6. Evaluate the model on the held-out test set.

## Model Architecture

The baseline CNN uses a sequence of convolutional blocks to learn image features:

- Convolutional layers with **32, 64, 128, and 256 filters**.
- Max-pooling layers to reduce spatial dimensions.
- A flattening layer followed by a **256-unit dense layer**.
- **Dropout (0.5)** to help reduce overfitting.
- A **10-unit softmax output layer** for the fracture classes.

The model is trained with the **Adam optimizer** and **sparse categorical cross-entropy** loss. Training is configured for up to **20 epochs**, with early stopping based on validation loss.

## Results

| Metric | Result |
|---|---:|
| Test accuracy | **22.86%** |
| Test images evaluated | 140 |

The test accuracy shows that this baseline model has limited ability to distinguish between the 10 categories. The result is reported as measured rather than presented as a successful classification system.

## Limitations and Future Improvements

- The dataset is relatively small for training a deep image-classification model.
- Differences between the number of images in each class may make learning more difficult.
- The baseline CNN may not learn sufficiently useful visual features from the available training data.
- Test accuracy alone does not describe every type of classification error.

Possible next steps include experimenting with transfer learning (for example, MobileNetV2), data augmentation, and further evaluation with per-class precision, recall, F1-scores, and a confusion matrix.

## Repository Contents

- `Bone Break Classification Notebook.ipynb` — notebook containing the data preparation, CNN training, and evaluation workflow.

## Disclaimer

This project is for educational and portfolio purposes only. The model is experimental, has limited test performance, and is **not suitable for clinical use, diagnosis, or medical decision-making**.
