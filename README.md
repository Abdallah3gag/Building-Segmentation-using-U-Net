# Building Segmentation using U-Net

## Overview

This project focuses on **Building Segmentation from Satellite Images** using a deep learning approach based on the **U-Net architecture with a ResNet34 encoder**. The goal is to accurately identify and segment building regions at the pixel level from aerial imagery.

The project covers the complete deep learning workflow, including data exploration, preprocessing, model training, evaluation, and visualization of predictions.

---

## Dataset

The dataset consists of satellite images and their corresponding binary masks:

* **Train Images:** 3,425
* **Validation Images:** 100
* **Test Images:** 250

Each mask contains:

* **0** → Background
* **255** → Building

---

## Project Pipeline

### 1. Exploratory Data Analysis (EDA)

* Dataset inspection
* Image and mask visualization
* Mask value analysis
* Building coverage analysis

### 2. Data Preprocessing

* Image resizing
* Normalization
* Mask binarization
* PyTorch Dataset & DataLoader creation

### 3. Model Architecture

* U-Net
* ResNet34 Encoder (ImageNet Pretrained Weights)

### 4. Training

* Binary Cross Entropy (BCE) Loss
* Dice Loss
* Adam Optimizer

### 5. Evaluation Metrics

* Dice Score
* Intersection over Union (IoU)

### 6. Visualization

* Ground Truth Masks
* Predicted Masks
* Overlay Visualization

---

## Model Architecture

* **Architecture:** U-Net
* **Encoder:** ResNet34
* **Framework:** PyTorch
* **Library:** Segmentation Models PyTorch (SMP)

---

## Results

### Test Performance

| Metric     | Score  |
| ---------- | ------ |
| Dice Score | 0.7997 |
| IoU Score  | 0.6678 |

The model achieved strong segmentation performance and demonstrated good generalization on unseen satellite imagery.

---

## Project Structure

```text
├── data/
│   ├── train/
│   ├── train_mask/
│   ├── validate/
│   ├── validate_mask/
│   ├── test/
│   └── test_mask/
│
├── notebooks/
│   └── building_segmentation.ipynb
│
├── saved_models/
│   └── best_model.pth
│
├── images/
│   ├── predictions/
│   └── overlays/
│
├── README.md
```


---

## Conclusion


A U-Net model with a ResNet34 encoder was successfully trained for building segmentation from satellite imagery. The model achieved a Dice Score of **0.80** and an IoU Score of **0.67** on the test set, demonstrating its effectiveness in extracting building footprints from aerial images. This project highlights the application of deep learning techniques in remote sensing and semantic segmentation tasks.

---

Abdallah
