# Multimodal Early Detection of Parkinson's Disease

## Overview
This repository contains an end-to-end deep learning pipeline for the early detection of Parkinson's Disease. It utilizes a multimodal architecture that fuses 3D volumetric MRI scans with tabular clinical data (UPDRS, MoCA, Age, Gender) to achieve high-accuracy diagnostic predictions.

## Architecture
- **Vision Branch:** 3D ResNet-50 (Pre-trained on MedicalNet weights)
- **Clinical Branch:** 4-Feature Multi-Layer Perceptron (MLP)
- **Fusion Node:** Feature concatenation followed by a fully connected classification head.

## Baseline Comparisons
To validate the deep learning approach, classical machine learning baselines (Random Forest, SVM, Logistic Regression, Decision Trees) were established using **SMOTE** for class balancing and **Chi-Square** for feature selection. 

## Repository Structure
- `notebooks/`: Contains the complete training, EDA, and evaluation pipeline (`.ipynb`).
- `src/`: Deployment and inference scripts.
- `models/`: Directory for saved PyTorch model weights (`.pth`).
- `data/`: Directory for clinical CSVs and dataset splits.

## Usage
To test the inference script locally:
```bash
python src/run_inference.py --mri "path/to/scan.nii" --updrs 45.0 --moca 22.0 --age 68 --gender 1