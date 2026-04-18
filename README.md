# CNN Object Localization

This project focuses on building a convolutional neural network (CNN) for object localization and detection using image data.

## Overview
The goal was to train a model that can both classify objects and predict their position in an image using bounding boxes.

## What I did
- Built CNN architecture for object localization and detection
- Predicted bounding boxes (x, y, width, height) and class labels
- Implemented custom loss combining:
  - Classification loss
  - Localization loss
- Used IoU (Intersection over Union) as evaluation metric
- Trained and evaluated multiple model architectures

## Dataset
- Modified MNIST-based dataset with noisy images
- Objects randomly positioned, scaled, and rotated

## Results
- Achieved >90% classification accuracy
- IoU score above 0.5 for localization performance

## Tech Stack
- Python
- PyTorch
- NumPy
- Matplotlib

## Key Takeaways
- Learned how deep learning models handle spatial information in images
- Gained experience with object detection pipelines and evaluation metrics
