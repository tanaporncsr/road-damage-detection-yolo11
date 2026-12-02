# Road Damage Detection with YOLO11 under Normal and Low-light Conditions

A team project exploring road damage detection under normal and synthetic low-light conditions using YOLO11.

The project focuses on detecting three types of road damage: potholes, cracks, and manholes. It investigates the impact of synthetic low-light training on object detection performance.

## Project Overview

Road damage detection can support road inspection and driving safety. However, low-light conditions may reduce image details and affect detection performance.

This project uses YOLO11 models to investigate road damage detection under different lighting conditions and compare model performance using a consistent test dataset.

## Dataset

- Source: [Road Damage Dataset – Potholes, Cracks and Manholes](https://www.kaggle.com/datasets/lorenzoarcioni/road-damage-dataset-potholes-cracks-and-manholes)
- Total images: 2,004 after duplicate removal
- Classes: Pothole, Crack, and Manhole
- Image resolution: 640 × 360 pixels

The dataset was divided into training, validation, and test sets using group-based splitting to reduce data leakage between visually similar video frames.

## Methodology

### Synthetic Low-Light Generation

Synthetic low-light images were generated from original images using:
- Gamma correction
- Brightness reduction
- Gaussian noise

Original and corresponding low-light images were kept within the same data split.

### Model Experiments

Four experiments were conducted by the team:

| Experiment | Model | Training Data |
|---|---|---|
| E1 | YOLO11n (HBB) | Original |
| E2 | YOLO11s (HBB) | Original |
| E3 | YOLO11s (HBB) | Original + Synthetic Low-Light |
| E4 | YOLO11s-OBB | Original + Synthetic Low-Light |

All experiments used the same test sets: original and synthetic low-light images.

## Results

The following results are from the team's test-set evaluation.

| Experiment | Test Set | Precision | Recall | mAP50 | mAP50-95 |
|---|---|---:|---:|---:|---:|
| E2 | Original | 0.543 | 0.526 | 0.481 | 0.205 |
| E2 | Low-Light | 0.413 | 0.254 | 0.219 | 0.088 |
| E3 | Original | 0.565 | 0.483 | 0.484 | 0.199 |
| E3 | Low-Light | 0.557 | 0.399 | 0.424 | 0.177 |

### Key Findings

- Models trained only on original images showed reduced performance under low-light conditions.
- Adding synthetic low-light images improved E3's performance on the low-light test set.
- E2 to E3 provides a direct comparison of the effect of synthetic low-light training.

## My Contribution

As a member of the five-person project team, I was responsible for:

- Training YOLO11s models using horizontal bounding boxes (HBB) in Experiments E2 and E3.
- Comparing training with original images against training with original and synthetic low-light images.
- Evaluating model performance under normal and low-light conditions using Precision, Recall, mAP50, and mAP50-95.

## Limitations

- The test set contained 201 images.
- Synthetic low-light images were used instead of real nighttime images.
- Each experiment was trained once, so small performance differences should be interpreted cautiously.
- The results may not generalize to different roads, cameras, or real-world nighttime conditions.

## Technologies

- Python
- YOLO11
- Ultralytics
- PyTorch
- Google Colab
- Object Detection
- Image Processing

## Acknowledgements

This project was completed as a five-member team project for the Image Processing course at Chiang Mai University.

Dataset: [Road Damage Dataset – Potholes, Cracks and Manholes](https://www.kaggle.com/datasets/lorenzoarcioni/road-damage-dataset-potholes-cracks-and-manholes)
