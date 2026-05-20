

A deep learning system that classifies cow meat as **Fresh** or **Spoiled** using real-world market images.

## Overview

This project compares three deep learning architectures for meat spoilage detection:
- **ResNet50** - 100% accuracy
- **EfficientNet-B0** - 97.75% accuracy  
- **Vision Transformer (ViT)** - 99.84% accuracy

The models were trained on the MeatScan dataset containing real-world images from Ghanaian markets with varying lighting conditions, camera angles, and backgrounds.

## Results

| Model | Best Accuracy | Best F1 Score | Training Time | Parameters |
|-------|--------------|---------------|---------------|------------|
| ResNet50 | **100%** | 1.0000 | 1 hour | 25.6M |
| EfficientNet-B0 | 97.75% | 0.9860 | 1 hour | 5.3M |
| Vision Transformer | 99.84% | 0.9984 | 2 hours | 86.6M |

## Dataset

- **Source:** MeatScan dataset
- **Total images:** 4,317 (after filtering 438 corrupted files)
- **Classes:** Fresh / Spoiled
- **Split:** 70% train / 15% validation / 15% test
https://drive.google.com/drive/folders/1JIjmBypW2ky1Pw4yL1L04hDUpyK2J7u0?usp=sharing


## Preprocessing

| Step | Details |
|------|---------|
| Resize | 224×224 pixels |
| Normalization | mean=[0.5,0.5,0.5], std=[0.5,0.5,0.5] |
| Augmentation | Horizontal flip (50%), Rotation (±10°), Brightness (±20%) |

## Model Architecture

### ResNet50
- 50-layer CNN with skip connections
- Pre-trained on ImageNet
- Final layer replaced with 2-class output

### EfficientNet-B0
- Compound scaling for efficiency
- Pre-trained on ImageNet
- Classifier head replaced for binary classification

### Vision Transformer (ViT)
- 16×16 image patches
- Self-attention mechanism
- Pre-trained on ImageNet-21k

