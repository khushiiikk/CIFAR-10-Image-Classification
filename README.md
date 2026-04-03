# 🎯 CIFAR-10 Image Classification

<div align="center">

[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://tensorflow.org)
[![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)](https://keras.io)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

**🧠 Deep Learning | 🖼️ Computer Vision | 🔥 CNN Architecture**

<p align="center">
  <img src="https://img.shields.io/badge/Accuracy-~85%25-success?style=flat-square" />
  <img src="https://img.shields.io/badge/Epochs-30-blue?style=flat-square" />
  <img src="https://img.shields.io/badge/Parameters-1.2M-orange?style=flat-square" />
</p>

</div>

---

## ✨ What's Inside?

<table>
<tr>
<td width="50%">

### 🎨 **10 Classes to Classify**
✈️  Airplane    🚗  Automobile
🐦  Bird        🐱  Cat
🦌  Deer        🐶  Dog
🐸  Frog        🐴  Horse
🚢  Ship        🚚  Truck
plain
Copy

</td>
<td width="50%">

### 📊 **Dataset Stats**
| Metric | Value |
|--------|-------|
| Training Images | 50,000 |
| Test Images | 10,000 |
| Image Size | 32×32×3 |
| Classes | 10 |

</td>
</tr>
</table>

---

## 🏗️ Architecture Overview
┌─────────────────────────────────────────┐
│  INPUT (32×32×3)                        │
├─────────────────────────────────────────┤
│  🔷 Conv2D (32 filters) + ReLU          │
│  🔷 Conv2D (32 filters) + ReLU          │
│  🔽 MaxPool2D (2×2)                     │
│  🎲 Dropout (0.25)                      │
├─────────────────────────────────────────┤
│  🔷 Conv2D (64 filters) + ReLU          │
│  🔷 Conv2D (64 filters) + ReLU          │
│  🔽 MaxPool2D (2×2)                     │
│  🎲 Dropout (0.25)                      │
├─────────────────────────────────────────┤
│  🔷 Conv2D (128 filters) + ReLU         │
│  🔷 Conv2D (128 filters) + ReLU         │
│  🔽 MaxPool2D (2×2)                     │
│  🎲 Dropout (0.25)                      │
├─────────────────────────────────────────┤
│  📦 Flatten                             │
│  🔮 Dense (512) + ReLU                  │
│  🎲 Dropout (0.5)                       │
│  🎯 Dense (10) + Softmax                │
└─────────────────────────────────────────┘
plain
Copy

---

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/khushiikkk/CIFAR-10-Image-Classification.git

# Navigate to project
cd CIFAR-10-Image-Classification

# Install dependencies
pip install tensorflow matplotlib numpy

# Run the notebook/script
python cifar10_classification.py
📈 Training Progress
<details>
<summary>🖱️ <b>Click to see training curves</b></summary>
Table
Accuracy	Loss
📈 Training acc increases steadily	📉 Training loss decreases consistently
📊 Validation acc plateaus after ~20 epochs	📊 Validation loss stabilizes with mild fluctuations
✅ Good generalization, mild overfitting	🎯 Model converges successfully
</details>
🎮 Interactive Features
🖼️ Visualize Samples — See 4×4 grid of training images with labels
📊 Plot History — Track accuracy/loss over 30 epochs
🔮 Make Predictions — Test model on unseen images
⚡ Real-time Inference — Get predictions in milliseconds
🛠️ Tech Stack
<p align="center">
  <img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white" height="30"/>
  <img src="https://img.shields.io/badge/Keras-D00000?style=flat&logo=keras&logoColor=white" height="30"/>
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" height="30"/>
  <img src="https://img.shields.io/badge/Matplotlib-11557c?style=flat&logo=python&logoColor=white" height="30"/>
</p>
