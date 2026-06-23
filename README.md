# Vehicle Re-Identification using Deep Learning

## Overview

Vehicle Re-Identification (Vehicle Re-ID) is a computer vision task that aims to identify the same vehicle across multiple non-overlapping camera views. This project implements a deep learning-based Vehicle Re-ID system using the VeRi dataset and a ResNet50 backbone trained with Triplet Loss for discriminative feature learning.

The model learns robust feature embeddings that enable matching vehicles despite variations in viewpoint, illumination, image quality, and partial occlusions.

---

## Problem Statement

Given images of vehicles captured from different cameras, the objective is to correctly match images belonging to the same vehicle. The challenge lies in learning discriminative visual representations that remain consistent across different environmental and camera conditions.

---

## Dataset

### VeRi (Vehicle Re-Identification Dataset)

* 50,000+ vehicle images
* 776 unique vehicle identities
* Images captured from 20 different cameras
* Real-world urban traffic surveillance environment

### Challenges Addressed

* Viewpoint variation
* Illumination changes
* Occlusions
* Resolution differences
* Similar-looking vehicles

---

## Methodology

### Data Preprocessing

* Image resizing
* Normalization
* Data augmentation using horizontal flipping

### Feature Extraction

A pretrained ResNet50 network was used as the backbone for feature extraction. The deeper layers were fine-tuned to adapt the model to the vehicle re-identification task.

### Metric Learning

Triplet Loss was employed to learn discriminative feature embeddings by:

* Minimizing the distance between images of the same vehicle
* Maximizing the distance between images of different vehicles

### Hard Negative Mining

Hard negative mining was incorporated during training to improve the model's ability to distinguish visually similar vehicles.

---

## Model Pipeline

```text
Vehicle Image
      ↓
Data Preprocessing
      ↓
ResNet50 Backbone
      ↓
Feature Embedding Generation
      ↓
Triplet Loss Training
      ↓
Similarity Matching
      ↓
Vehicle Retrieval
```

---

## Evaluation Metrics

The model was evaluated using standard Re-Identification metrics:

* Rank-1 Accuracy
* Mean Average Precision (mAP)

---

## Results

The trained model demonstrated strong performance in identifying vehicles across varying viewpoints, lighting conditions, and occlusions.

| Metric                       | Score |
| ---------------------------- | ----- |
| Rank-1 Accuracy              | 91.6% |
| Mean Average Precision (mAP) | 94.3% |

---

## Technologies Used

* Python
* PyTorch
* Torchvision
* NumPy
* Pandas
* Matplotlib
* PIL (Pillow)

---

## Repository Structure

```text
Vehicle-ReID/
│
├── finalcode.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

---

## Installation

```bash
pip install -r requirements.txt
```

---

## Usage

1. Download the VeRi dataset.
2. Update dataset paths in the notebook.
3. Open `finalcode.ipynb`.
4. Run the notebook sequentially to train and evaluate the model.

---

## Future Improvements

* Vision Transformer (ViT) based architectures
* Attention mechanisms for feature enhancement
* Multi-task learning with vehicle attributes
* Real-time deployment for intelligent traffic surveillance

---

## Author

**Neha Chaudhary**

Electrical Engineering | Artificial Intelligence & Machine Learning

---

## License

This project is intended for academic and educational purposes.
