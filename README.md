# 🧑‍🏫 Convolutional vs. Fully Connected Neural Networks

This project is an **educational report** that compares **Fully Connected Neural Networks (FCNNs)** and **Convolutional Neural Networks (CNNs)**.  
Using the CIFAR-10 dataset, it demonstrates how architectural differences affect model complexity, training behavior, and classification performance.

---

## ✨ Key Contents

### Jupyter Notebook
- **`cnn_vs_fully_connected.ipynb`**  
  Contains the full workflow, organized into the following sections:
  - **Introduction** — overview of the assignment goals  
  - **Dataset & Preprocessing** — CIFAR-10 with transforms and dataloaders  
  - **Visualization** — sample images from each class  
  - **Fully Connected Network** — large-scale FCNN (~33M trainable parameters) implemented with PyTorch layers (`Linear`, `ReLU`, `Dropout`)  
  - **CNN Architecture** — convolutional layers with pooling and dropout, designed to match parameter count  
  - **Training Loop** — loss/accuracy tracking for train & validation sets  
  - **Evaluation** — accuracy and loss curve visualization, model saving

---

## 🧱 Project Structure
```
cnn_vs_fully_connected.ipynb   # Educational notebook comparing CNNs and FCNNs
```

---

## 🎯 Educational Context
Developed as a **deep learning assignment**, this project helps students understand:
- Why CNNs generally outperform FCNNs on image data  
- How architectural choices impact parameter count and training dynamics  
- The role of visualization in comparing models  

It serves as a **practical learning resource** for neural network fundamentals.

---

📚 Made for education — bridging theory and practice in deep learning.
