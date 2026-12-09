# Human-Protein-Atlas

![HPA](data/HPA.jpg)
![HPA3](data/HPA3.jpg)
https://www.kaggle.com/c/hpa-single-cell-image-classification

## Why is This Challenge Hard?
* Dedicated scoring rules specific to this challenge.
* Scoring metric is hard to develop.
* Complext submission file format.
* Notebook only challenge (all libraries have to uploaded. No internet access. No logs.)
* Test set coverage kept secret.
* No available baseline.
* Large participant of Kaggle ‘grand masters’.
* Prerequisites: based on previous single cell classification challenge. https://www.kaggle.com/c/human-protein-atlas-image-classification.

## Challenge Overview
* Data: High resolution microscopy images of cells.
* Labels: Protein locations together for all cells in the image.
* Objective: Find protein localizations within a population of cells.
* Rational: Current machine learning models for give a summary of the entire population of cells only.
* Train: 87000 files of four channel images (150 GB).
* Test: 2236 files of four channel images.
* Example labels: 
   + Image ID: 5c27f04c-bb99-11e8-b2b9-ac1f6b6435d0, labels: 8|5|0
   + Iamge ID: 5fb643ee-bb99-11e8-b2b9-ac1f6b6435d0, labels: 14|0

![labels](data/HPA2.jpg)

## Evaluation Metric
* mAP: Mean (over classes) of Average Precision for object detection
* Average Precision (AP): the area under the precision-recall curve
  + The confidence values are critical for this metric
* For the PASCAL VOC challenge, a prediction is positive if IoU ≥ 0.5

## First Attempt
* Use Mmdetection framework
* Provides a large model zoo
* Black box approach
* Use MaskRCNN to generates a pixel-level outline (segmentation mask)

![HPA4](data/HPA4.jpg)

## Second Attempt
* Use only single label images.
* Using CellSegmentator we can focus on each cell, and train a classifier with known labels.
* Resnet50
* Resize to 1024x1024 pixels
* ImageNet normalization
* Metrics: accuracy, precision
* Loss: Initially cross entropy
* Second model, for each image:
   + Use cell segmentator to create a mask
   + Calculate bounding boxes using OpenCV
   + Cut out, pad to square, and resize each box
   + Get slide predictions using the first model
   + Keep only highly confidence classes
   + Automate for parallel run
   + Problem: Cell Segmentation Does Not Scale
   + Solution: using Cellpose, adding flow considerations to solve watershed algorithm multi basin problem. https://www.cellpose.org/

## Class Imbalance
* Data augmentation
* github.com/albumentations-team
* Class weight
* Focal Loss: a modified cross-entropy loss function in machine learning that reduces the impact of easy-to-classify examples so a model focuses on hard or misclassified cases.
  + https://arxiv.org/abs/1708.02002
* Multi label stratified K-fold
  + https://github.com/trent-b/iterative-stratification
* More data
  + 82495 images from HPA

## More Optimizations
* Class activation maps for confidence.
* GRAD-CAM: a deep learning explainability technique that creates a visual heatmap (improves the first class activation map).
* Puzzle-CAM, weakly-supervised semantic segmentation (WSSS) that improves object localization by matching features from separate image patches with those of the full image. Introduced in 2021 by Sanghyun Jo and In-Jae Yu (published at ICIP 2021), it helps models highlight an entire object rather than just its most obvious, discriminative part.

https://arxiv.org/abs/2101.11253.