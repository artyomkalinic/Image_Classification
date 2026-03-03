# Deep Learning for Pet Breed Classification and Image Generation

## Project Overview

This project investigates deep learning approaches for fine-grained image classification and generative modeling using pet face datasets.

The work consists of three main parts:

- Custom CNN design for binary and multi-class classification
- Transfer Learning with state-of-the-art architectures (VGG16, VGG19, ResNet)
- Generative modeling using GAN for synthetic pet image generation

The study focuses on performance comparison, generalization ability, and interpretability of convolutional neural networks.

---

### 1. Pet Faces Dataset – Custom CNN Architecture

#### Dataset

- 13 cat breeds
- 23 dog breeds
- 200 images per class
- Total: 7,200 images
- Images are centered and preprocessed

#### Tasks

- Binary classification (cat vs dog)
- Multi-class classification (36 breeds)

#### Data Processing

- Stratified train/test split to preserve class distribution
- Image normalization
- Custom CNN architecture implemented from scratch
- Hyperparameter tuning (learning rate, filters, network depth)

#### Results

**Multi-class classification:**
- Final train accuracy: 70.3%
- Final test accuracy: 61.0%
- Top-3 test accuracy: 84.7%
- Final test loss: 1.36

**Binary classification:**
- Accuracy: 94.2%

#### Observation

The gap between train and test accuracy indicates moderate overfitting.  
Top-3 accuracy shows that the model often predicts visually similar breeds among its top candidates.

Confusion matrix analysis reveals strong performance in distinguishing cats vs dogs, while intra-breed classification remains more challenging due to fine-grained visual differences.

---

### 2. Oxford-IIIT Pet Dataset – Transfer Learning

#### Dataset
Oxford-IIIT Pet Dataset (37 classes)

#### Pretrained architectures used

- VGG16
- VGG19
- ResNet

#### Transfer learning strategy

- Pretrained ImageNet weights
- Final classification layers replaced
- Fine-tuning of top layers
- Optimization using modern deep learning frameworks

#### Results

| Model  | Test Accuracy |
|--------|---------------|
| VGG16  | 79.9%         |
| VGG19  | 69.9%         |
| ResNet | 79.8%         |

- **Binary classification (best model):** 89.3%

**Additional metrics:**
- Top-3 accuracy evaluated
- Confusion matrix constructed
- Model comparison performed

#### Model Comparison Insights

- VGG16 and ResNet demonstrate strong generalization performance
- VGG19 underperforms, potentially due to increased model depth and optimization sensitivity
- Transfer learning significantly improves performance compared to training from scratch

---

### 3. Model Interpretability – Grad-CAM

Grad-CAM was applied to visualize class-discriminative regions.

For selected images:

- Activation maps highlight key facial features
- Model attention focuses primarily on ears, snout, and fur patterns

Visualization confirms that learned representations correspond to meaningful visual cues. This improves interpretability and trust in model predictions.

---

### 4. Generative Modeling with GAN

A Generative Adversarial Network was implemented to generate synthetic pet faces.

#### Experiment setup

- Training on resized images (64x64)
- Generator and discriminator implemented in PyTorch
- Adversarial loss optimization

#### Results

- Generated images capture key structural features
- Hybrid-like samples demonstrate the model's ability to interpolate between visual classes
- Potential application: data augmentation

---

## Key Takeaways

- Transfer learning significantly boosts classification accuracy
- Residual connections improve training stability in deeper networks
- Fine-grained classification remains challenging even with deep CNNs
- GAN-based generation shows promising qualitative results

---

## Technologies

- Python
- TensorFlow / Keras
- PyTorch
- VGG16 / VGG19
- ResNet
- Grad-CAM
- GAN