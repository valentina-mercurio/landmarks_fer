# landmarks_fer
Master’s thesis about facial expression recognition from short video sequences based on 68 facial landmarks. The study is comparing the baseline model, multilayer perceptron, delta method, and long-short term memory networks for understanding the impact of static geometry and dynamics on emotions classification.

# Facial Expression Recognition with Facial Landmarks

This repository contains the code and materials developed for my Master's thesis on **facial expression recognition (FER)** from short video clips using **68 facial landmarks**.

## Overview

The project investigates how facial landmarks can be used to model emotions through both **static geometric information** and **temporal dynamics**.  
Different approaches were compared, including:

- **Logistic Regression** baseline
- **Multi-Layer Perceptron (MLP)**
- **Fine-tuned model**
- **Delta-based features**
- **RNN / LSTM**

The main goal is to evaluate whether facial expressions are better represented as **static facial configurations** or as **dynamic geometric patterns evolving over time**.

## Main components

- Landmark extraction from facial images and video frames
- Landmark normalization and preprocessing
- Frame selection from short video clips
- Static and temporal feature representation
- Classification in **3-class** and **2-class** emotion settings
- Comparative evaluation of multiple models

## Repository structure

```text
.
├── data/              # Dataset-related files or processed samples
├── notebooks/         # Jupyter notebooks for experiments and analysis
├── src/               # Source code for preprocessing, modeling, and evaluation
├── results/           # Outputs, plots, confusion matrices, and figures
├── models/            # Saved models or checkpoints
└── README.md          # Project description
```

## Research focus

This thesis highlights the importance of **temporal information** in landmark-based FER.  
The results suggest that facial expressions are more effectively captured when modeled as **evolving geometric structures** rather than purely static facial shapes.

## Technologies

- Python
- TensorFlow / Keras
- NumPy
- OpenCV
- Matplotlib
- Scikit-learn

## Notes

This repository was created for academic and research purposes as part of my Master's thesis work.

## Author

**Valentina Mercurio**  
Master's Thesis Project
