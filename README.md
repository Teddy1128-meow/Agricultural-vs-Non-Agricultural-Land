# 🌍 AI Capstone Project: Agricultural Land Classification Using Satellite Imagery

## 📌 Project Overview

This AI Capstone Project is a hands-on deep learning project focused on **binary image classification using satellite imagery**. The project simulates a real-world scenario where you act as an **AI Engineer at a fertilizer company**, tasked with automatically classifying land as **agricultural** or **non-agricultural**.

Manual land classification from satellite images is time-consuming and error-prone. This project demonstrates how **deep learning models—Convolutional Neural Networks (CNNs) and Vision Transformers (ViTs)**—can automate this task, saving time and enabling data-driven decision-making for agricultural and environmental applications.

---

## 🎯 Project Objectives

- Automatically classify satellite images into **agricultural** and **non-agricultural** land
- Compare **memory-based vs generator-based data loading**
- Build models using **Keras (TensorFlow) and PyTorch**
- Apply **transfer learning** to improve model performance
- Evaluate models using standard classification metrics
- Produce a complete, professional AI solution

---

## 🗂 Dataset Description

The dataset consists of satellite images organized into two folders:

dataset/
├── class_0_non_agri/   # Non-agricultural land images
└── class_1_agri/       # Agricultural land images

- Binary classification task
- Labels:
  - `0` → Non-agricultural land
  - `1` → Agricultural land
- Images are resized (e.g., 64×64 pixels)
- Pixel values normalized to [0, 1]
- Balanced dataset used to reduce class bias

---

## 🧪 Project Structure & Modules

This capstone is structured into **four modules**, each focusing on a critical deep learning concept.

---

## 🧩 Module 1: Data Preparation & Exploration

**Objective:** Learn efficient data loading and preprocessing techniques

### Tasks
- Load satellite images using Python `os`
- Compare memory-based vs lazy (generator-based) loading
- Visualize image samples
- Resize and normalize images
- Apply basic data augmentation

### Key Takeaways
- Memory-based loading is fast but uses more RAM
- Generator-based loading is scalable and memory-efficient
- Proper preprocessing improves training stability

---

## 🧠 Module 2: CNN Model Development (Keras & PyTorch)

**Objective:** Design and train CNN-based classifiers

### Keras (TensorFlow)
- High-level API for rapid development
- Sequential CNN architecture:
  - Convolutional layers
  - Pooling layers
  - Fully connected layers
- Optimizer: Adam
- Loss function: Binary Cross-Entropy

### PyTorch
- Custom `nn.Module` CNN implementation
- Explicit forward pass and training loop
- Custom `Dataset` and `DataLoader`

### Evaluation Metrics
- Accuracy
- Precision
- Recall
- Confusion Matrix

**Result:** CNN models achieved high accuracy (>95%) on the validation dataset.

---

## 🤖 Module 3: Vision Transformers & CNN–ViT Hybrid

**Objective:** Implement advanced models and apply transfer learning

### Vision Transformers (ViT)
- Images split into fixed-size patches
- Patches treated as sequences
- Self-attention captures global spatial relationships
- Positional embeddings preserve spatial order

### CNN–ViT Hybrid Model
- CNN backbone extracts local spatial features
- Transformer encoder captures long-range dependencies
- Classification head predicts land type

### Transfer Learning
- Pre-trained CNN weights loaded into the hybrid model
- CNN backbone fine-tuned on satellite imagery
- Transformer layers trained from scratch

This hybrid approach combines **local feature extraction** with **global context modeling**, resulting in improved performance.

---

## 📊 Module 4: Final Evaluation & Analysis

**Objective:** Consolidate results and compare models

### Metrics Used
- Accuracy
- Precision
- Recall
- F1-Score
- ROC–AUC
- Log Loss
- Confusion Matrix
- Classification Report

### Findings
- CNN–ViT hybrid achieved the best overall results
- Dropout and validation monitoring reduced overfitting
- Vision Transformers handled complex spatial patterns effectively

---

## 🛠️ Tools & Technologies

- **Programming Language:** Python
- **Deep Learning Frameworks:** TensorFlow / Keras, PyTorch
- **Libraries:** NumPy, Matplotlib, Scikit-learn
- **Environment:** Jupyter Notebooks
- **Hardware:** CPU or CUDA-enabled GPU

---

## 📈 Results Summary

- Achieved **>95% classification accuracy**
- Successfully applied **transfer learning**
- Compared Keras and PyTorch implementations
- Built CNN, ViT, and CNN–ViT hybrid models
- Demonstrated real-world AI applicability

---

## 🌱 Real-World Applications

- Agricultural land monitoring
- Precision farming
- Fertilizer demand forecasting
- Climate change analysis
- Urban expansion detection
- Disaster response and land-use planning

---

## 🧠 Key Learnings

- Data handling is as important as model architecture
- CNNs are excellent at local feature extraction
- Vision Transformers capture global context
- Hybrid models often outperform standalone approaches
- Framework choice depends on flexibility vs simplicity needs

---

## 🚀 Future Improvements

- Extend to multi-class land classification
- Use higher-resolution satellite imagery
- Apply self-supervised or foundation models
- Deploy models as a web or cloud application

---

## 📂 Deliverables

- Jupyter notebooks for all modules
- Trained CNN and CNN–ViT hybrid models
- Evaluation metrics and visualizations
- Complete project documentation

---

## 🏁 Final Note

This capstone project demonstrates how deep learning can solve **real-world industry problems**. From basic data handling to advanced hybrid architectures, this project builds practical, transferable skills for careers in AI, agriculture technology, and geospatial analytics.

Feel free to fork this repository, experiment with new datasets, and extend the models further 🚀
