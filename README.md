# CIFAR-10 Self-Training Experiment

This project investigates semi-supervised learning through self-training on the CIFAR-10 dataset.

## Experimental Setup
- 500 labelled images (50 per class).
- 45,000 unlabelled images.
- CNN trained from scratch.
- Three random seeds: 42, 123, and 2026.

## Methods
- Confidence-based pseudo-labeling (threshold: 0.90).
- Consistency-based verification using horizontal flipping.
- Real-label control experiment.
- Threshold sensitivity analysis.

## Key Findings
- Both self-training methods showed some early improvement, but gains were inconsistent.
- Pseudo-label accuracy generally decreased across rounds.
- The real-label control achieved better test accuracy than both self-training methods.

## Files
- `Self_Training_Experiment.ipynb` — Complete implementation and experimental results.
- `Self_Training_Report.pdf` — Experimental analysis and conclusions.
