# 🧠 Explainable Hybrid Quantum Transfer Learning Framework for MRI-based Brain Tumor Detection and Multi-class Classification using YOLO26n and Swin Transformer

<p align="center">

**A Hybrid Deep Learning and Quantum Machine Learning Approach for Brain MRI Classification**

</p>

## 📌 Project Overview

Brain tumors are among the serious neurological disorders that require accurate and timely diagnosis. Magnetic Resonance Imaging (MRI) plays an important role in identifying and classifying different types of brain tumors.

This project proposes an intelligent brain tumor classification system using a hybrid architecture that combines **YOLO26n Classification, Swin Transformer, and Quantum Machine Learning (QML)**.

The proposed system aims to leverage the visual feature-learning capabilities of YOLO26n, the hierarchical feature extraction capabilities of Swin Transformer, and the quantum-based learning capabilities of a Quantum Neural Network (QNN).

The model classifies brain MRI images into four categories:

- Glioma
- Meningioma
- Pituitary Tumor
- No Tumor

The ultimate objective is to investigate whether integrating classical deep learning architectures with quantum machine learning can improve brain tumor classification performance.

---

## 🎯 Project Objectives

- Develop an intelligent brain tumor classification system using MRI images.
- Implement YOLO26n Classification for visual feature learning.
- Integrate Swin Transformer for hierarchical feature extraction.
- Incorporate a Quantum Neural Network for quantum-based feature learning.
- Develop a hybrid feature fusion architecture.
- Evaluate the proposed model against individual deep learning architectures.
- Visualize model predictions using Grad-CAM heatmaps.
- Analyze the performance of classical and hybrid quantum-classical models.

---

## 🏗️ Proposed System Architecture

The proposed architecture consists of five major stages:

```text
             Brain MRI Image
                    |
                    v
            Data Preprocessing
                    |
                    v
          YOLO26n Classification
                    |
                    v
          Swin Transformer
                    |
                    v
             Feature Fusion
                    |
                    v
        Quantum Neural Network
                    |
                    v
          Fully Connected Layer
                    |
                    v
             Softmax Layer
                    |
                    v
          Final Classification
                    |
        +-----------+-----------+
        |           |           |
      Glioma    Meningioma   Pituitary
                                |
                            No Tumor
```

### Architecture Components

**1. YOLO26n Classification**

- Learns visual representations from MRI images.
- Serves as a classical deep learning component.
- Provides a classification baseline and features for the hybrid architecture.

**2. Swin Transformer**

- Extracts hierarchical visual features.
- Uses shifted-window self-attention.
- Captures local and broader contextual information from MRI images.

**3. Feature Fusion**

- Combines relevant feature representations from the YOLO26n and Swin Transformer branches.
- Applies dimensionality reduction before quantum processing.

**4. Quantum Neural Network (QNN)**

- Uses a parameterized quantum circuit.
- Encodes classical features into quantum states.
- Applies quantum gates such as RX, RY, RZ, and CNOT.
- Uses quantum measurements to generate learned representations.

**5. Final Classification**

The final classification layer predicts one of the four categories:

- Glioma
- Meningioma
- Pituitary
- No Tumor

---

## 📂 Dataset

The project uses a brain MRI image dataset containing four classification categories.
https://www.kaggle.com/datasets/praneshrajs22mis0147/brain-tumor-mri-dataset-with-yolo-annotations

### Dataset Categories

| Category | Description |
|---|---|
| Glioma | MRI images associated with glioma tumors |
| Meningioma | MRI images associated with meningioma tumors |
| Pituitary | MRI images associated with pituitary tumors |
| No Tumor | MRI images without identified tumors |

### Dataset Structure

```text
Brain_Tumor_Dataset/
│
├── train/
│   ├── glioma/
│   ├── meningioma/
│   ├── notumor/
│   └── pituitary/
│
├── valid/
│   ├── glioma/
│   ├── meningioma/
│   ├── notumor/
│   └── pituitary/
│
└── test/
    ├── glioma/
    ├── meningioma/
    ├── notumor/
    └── pituitary/
```

The dataset is divided into training, validation, and testing sets.

**Note:** The dataset contains class-labelled MRI images rather than object-detection bounding-box annotations. Therefore, YOLOv11 Classification is used instead of YOLO object detection.

Dataset source and license details should be added here when confirmed.

---

## ⚙️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| PyTorch | Deep learning framework |
| Ultralytics YOLO26n | Image classification |
| Swin Transformer | Hierarchical feature extraction |
| PennyLane | Quantum machine learning |
| NumPy | Numerical computations |
| OpenCV | Image preprocessing |
| Matplotlib | Visualization |
| Scikit-learn | Model evaluation |
| Google Colab | Model development and GPU training |
| Streamlit | Optional application deployment |

---

## 🔬 Implementation Workflow

The project follows these implementation stages:

1. **Dataset Collection:** Organize MRI images into training, validation, and testing directories.
2. **Data Preprocessing:** Resize images, normalize pixel values, and perform data augmentation.
3. **YOLO26n Classification:** Train and evaluate the YOLO26n classification model.
4. **Swin Transformer:** Implement a pretrained Swin Transformer and fine-tune it for brain MRI classification.
5. **Feature Extraction:** Extract feature representations from the YOLO26n and Swin Transformer branches.
6. **Feature Fusion:** Combine the extracted features and reduce their dimensionality.
7. **Quantum Neural Network:** Implement a parameterized quantum circuit using PennyLane.
8. **Hybrid Model Training:** Train the integrated quantum-classical classification architecture.
9. **Performance Evaluation:** Evaluate the proposed model using standard classification metrics.
10. **Visualization:** Generate confusion matrices, prediction probability charts, and Grad-CAM heatmaps.
11. **Deployment:** Develop an optional interactive application using Streamlit.

---

## 📊 Evaluation Metrics

The proposed model will be evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Sensitivity
- Specificity
- ROC-AUC
- Confusion Matrix

Additionally, model parameters, training time, and inference time will be considered to evaluate computational efficiency.

---

## 📈 Model Comparison

The following models will be evaluated to understand the contribution of each architecture.

| Model | Purpose |
|---|---|
| YOLO26n Classification | Classical baseline |
| Swin Transformer | Transformer baseline |
| Swin Transformer + QNN | Hybrid quantum-classical baseline |
| YOLO26n + Swin Transformer + QNN | Proposed hybrid architecture |

The comparison will help determine whether the integration of quantum machine learning provides measurable benefits over classical approaches.

**Note:** Performance improvements are experimental objectives and will be reported only after actual model evaluation.

---

## 📁 Project Structure

```text
Brain-Tumor-Detection/
│
├── dataset/
│
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_yolo26n_training.ipynb
│   ├── 04_swin_transformer.ipynb
│   ├── 05_feature_fusion.ipynb
│   ├── 06_quantum_neural_network.ipynb
│   ├── 07_hybrid_model_training.ipynb
│   └── 08_model_evaluation.ipynb
│
├── models/
│
├── preprocessing/
│
├── feature_extraction/
│
├── quantum_model/
│
├── evaluation/
│
├── visualization/
│
├── app.py
│
├── requirements.txt
│
├── .gitignore
│
└── README.md
```

---

## 🚀 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/Brain-Tumor-Detection.git
```

### 2. Navigate to the Project Directory

```bash
cd Brain-Tumor-Detection
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate the Environment

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Project

The training notebooks can be executed using Google Colab or Jupyter Notebook.

---

## 💻 Computational Environment

The project is designed to support GPU-based model training through Google Colab.

| Component | Environment |
|---|---|
| Development | Google Colab |
| Programming | Python |
| Deep Learning | PyTorch |
| GPU Acceleration | Google Colab GPU |
| Quantum Simulation | PennyLane |
| Visualization | Matplotlib |

Quantum circuit simulation and transformer training may require significant computational resources. Dimensionality reduction and lightweight quantum circuits will be used to manage computational requirements.

---

## 🔮 Expected Outcomes

The expected outcomes of this project include:

- A trained brain MRI classification model.
- Classification of four brain MRI categories.
- A hybrid YOLO26n, Swin Transformer, and Quantum Neural Network architecture.
- Comparative performance analysis between classical and hybrid models.
- Visualization of model predictions and attention regions.
- An experimental evaluation of quantum machine learning for medical image classification.

---

## 🌱 Future Enhancements

- Extend the system to brain tumor localization.
- Integrate MRI tumor segmentation techniques.
- Explore additional quantum circuit architectures.
- Evaluate the model using multiple independent MRI datasets.
- Develop an interactive web-based diagnostic support interface.
- Investigate model explainability and cross-dataset generalization.

---

## 👨‍💻 Author

**Name:** Pranesh Raj S (22MIS0147)

**Project:** Intelligent Brain Tumor Detection Using Hybrid Swin Transformer and Quantum Machine Learning

**Domain:** Artificial Intelligence | Deep Learning | Medical Image Analysis | Quantum Machine Learning

**Framework:** YOLO26n + Swin Transformer + Quantum Neural Network

---
