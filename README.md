
# Chihuahua vs. Muffin — Image Classification

**ITAI 1378 – Computer Vision**  
**Lab 04 | Viviana Zamora**

## Project Overview

This project explores binary image classification using a fully connected neural network built with PyTorch to distinguish between images of Chihuahuas and muffins.

## Problem Statement

Chihuahuas and muffins can share similar visual characteristics, including colors, shapes, and textures. This project investigates how a neural network learns to distinguish between visually similar categories.

## Dataset

- Training images: 120
- Validation images: 30
- Total images: 150
- Training and validation split: 80/20
- Image dimensions: 64 × 64 pixels
- Classes: Chihuahua and Muffin

## Technical Approach

- Loaded and inspected the image dataset.
- Resized and normalized images.
- Converted images into PyTorch tensors.
- Implemented a fully connected neural network called MySkynet.
- Used stochastic gradient descent (SGD).
- Applied cross-entropy loss.
- Evaluated training and validation accuracy.
- Conducted an additional training experiment to investigate model performance.

## Model Architecture

| Layer | Units |
| --- | ---: |
| Input | 12,288 |
| Hidden Layer 1 | 128 |
| Hidden Layer 2 | 64 |
| Hidden Layer 3 | 32 |
| Output | 2 |

## Training Configuration

- Learning rate: 0.1
- Batch size: 16
- Initial training epochs: 3
- Additional training epochs: 5
- Total epochs: 8

## Results

| Performance Metric | Result |
| --- | ---: |
| Initial Training Accuracy | 72.50% |
| Initial Validation Accuracy | 80.00% |
| Peak Validation Accuracy | 86.67% |
| Final Training Accuracy | 91.67% |
| Final Validation Accuracy | 73.33% |

The highest observed validation accuracy was 86.67%, representing 26 correct predictions out of 30 validation images.

## Key Findings

- Additional training does not always improve validation accuracy.
- The difference between training and validation accuracy suggests possible overfitting.
- Small validation datasets can produce significant accuracy fluctuations.
- Prediction confidence does not guarantee correctness.
- Model evaluation is essential for understanding generalization.

## Technologies Used

- Python
- PyTorch
- Google Colab
- Jupyter Notebook

## Repository Contents

- `L04_VivianaZamora_ITAI_1378.ipynb` — Completed implementation and experiments.
- `L04_VivianaZamora_ITAI_1378.pdf` — Reflective journal, results analysis, challenges, and recommendations.
- `README.md` — Project documentation.

## How to Run

1. Download the Jupyter notebook.
2. Open it in Google Colab.
3. Run the setup and dataset-loading cells.
4. Execute the remaining cells in order.
5. Review the training results and prediction visualizations.

## Real-World Applications

- Product image classification
- Animal identification
- Manufacturing quality control
- Automated visual inspection

Additional training data and independent testing would be required before real-world deployment.

## Future Improvements

- Experiment with convolutional neural networks.
- Explore pretrained models and transfer learning.
- Apply image augmentation.
- Experiment with lower learning rates.
- Save the model with the best validation performance.
- Evaluate performance using an independent test dataset.

## Attribution and References

This project was completed using instructor-provided workshop materials for ITAI 1378 at Houston Community College.

- [PyTorch Transfer Learning Tutorial](https://docs.pytorch.org/tutorials/beginner/transfer_learning_tutorial.html)
- [PyTorch Optimization Tutorial](https://docs.pytorch.org/tutorials/beginner/basics/optimization_tutorial.html)

## Author

Viviana Zamora  
Applied Artificial Intelligence Student  
Houston Community College

[Main AI Portfolio](https://github.com/VivianaZam/Viviana-Zamora-AI-Portfolio)

