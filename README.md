# ✍🏻 MNIST Handwritten Digit Classifier - MLP (PyTorch)

<p align="center">
  <b>🔴🤖  Try the Live Demo on Hugging Face Spaces!</b> <br>
  <br>
  <a href="https://huggingface.co/spaces/LeonardoESS02/mnist_mlp_task">
    <img src="https://img.shields.io/badge/%20Hugging%20Face-Try%20here-blue?style=for-the-badge&logo=huggingface" alt="Try here">
  </a>
  <br>
  <a href="https://huggingface.co/spaces/LeonardoESS02/mnist_mlp_task"><b>👉 Try_here</b></a>
</p>

---

## 📌 Overview

A complete **end-to-end pipeline** for training a Multi-Layer Perceptron (MLP) to recognize handwritten digits (0–9) using **PyTorch**. The notebook walks through every step — from data loading and preprocessing to model training, evaluation, and saving the best model for deployment in a **Gradio app** hosted on **Hugging Face Spaces**.

> **🎯 Test Accuracy: ~98.4%** on the official MNIST test set!

---

## 🗂️ Notebook Contents

| Step | Description |
|------|-------------|
| **1️⃣ Setup** | Import libraries and fix random seeds for reproducibility |
| **2️⃣ Data Loading** | Download MNIST (60K train / 10K test) and convert images to tensors |
| **3️⃣ Train/Val Split** | Split 60K training images → 50K train + 10K validation |
| **4️⃣ Normalization** | Compute mean & std from training images only, apply `Normalize` transform |
| **5️⃣ Data Exploration** | Visualize sample images and check class balance |
| **6️⃣ Model Definition** | MLP architecture: `784 → 1024 → 512 → 256 → 10` with Dropout |
| **7️⃣ DataLoaders** | Batch size of 128; shuffle only for training |
| **8️⃣ Loss & Optimizer** | CrossEntropyLoss + AdamW (lr=0.001, weight decay=0.01) |
| **9️⃣ Training Loop** | Train with early stopping (patience=5), track best validation accuracy |
| **🔟 Evaluation** | Evaluate best model on the untouched official test set |
| **1️⃣1️⃣ Save Model** | Save weights (`mnist_mlp.pth`) + normalization stats for Gradio app |

---

## 🏗️ Model Architecture

    Input: [Batch, 1, 28, 28]
       ↓
    Flatten → [Batch, 784]
       ↓
    Linear(784 → 1024) → ReLU → Dropout(0.5)
       ↓
    Linear(1024 → 512) → ReLU → Dropout(0.5)
       ↓
    Linear(512 → 256) → ReLU → Dropout(0.4)
       ↓
    Linear(256 → 10)
       ↓
    Output: [Batch, 10] class scores

**Key techniques used to fight overfitting:**
- ✅ Dropout (50% / 50% / 40%)
- ✅ Weight decay (L2 regularization via AdamW)
- ✅ Early stopping (patience = 5 epochs)
- ✅ Best model checkpointing (highest validation accuracy)

---

## 📊 Results

| Metric | Value |
|--------|-------|
| **Best Validation Accuracy** | 98.28% (Epoch 19) |
| **Test Accuracy** | ~98.4% |
| **Training Epochs** | 24 (early stopped) |
| **Batch Size** | 128 |
| **Optimizer** | AdamW (lr=0.001) |
| **Loss Function** | CrossEntropyLoss |

---

## 📁 Repository Structure

    .
    ├── MLP_MNIST.ipynb       # 📓 Full training/testing pipeline notebook
    ├── README.md             # 📖 This file
    └── data/                 # 🗃️ MNIST data (auto-downloaded)

---

## 🚀 Live Demo

The trained model is deployed as an interactive Gradio app where you can:
- ✍️ **Draw** a digit with your mouse or finger if opened from a mobile phone.
- 🖼️ **Submit** the handwritten digit you just did.
- 🔍 Get **real-time predictions** with confidence scores.

👉 **[Try_here](https://huggingface.co/spaces/LeonardoESS02/mnist_mlp_task)**

---

## 🛠️ How to Run

1. **Clone the repository**
       git clone <your-repo-url>
       cd <your-repo-name>

2. **Install dependencies**
       pip install torch torchvision numpy matplotlib

3. **Open the notebook**
       jupyter notebook MLP_MNIST.ipynb

4. **Run all cells** to train the model and save weights.

---

## 📦 Saved Artifacts (for Deployment)

After training, the notebook saves:
- `mnist_mlp.pth` — best model weights
- `mean` & `std` — normalization constants (must be used in the Gradio app)

> ⚠️ **Important:** The Gradio app must use the **same mean (0.1307)** and **std (0.3082)** for normalization as the training pipeline.

---


<p align="center">
  Made with ❤️ and PyTorch | Deployed with 🤗 Hugging Face Spaces
</p>
<p align="center">
    in collaboration between Laozan Essmael & Joury Deeba
</p>
<p align="center">
    WE KNOW IT'S NOT THE BEST, BUT IT'S WORKING 🥰
</p>
