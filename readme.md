# Brain Tumor Detection using CNN

This project implements a Convolutional Neural Network (CNN) for detecting brain tumors from MRI images. The notebook [`Brain Tumor Detection.ipynb`](./Brain%20Tumor%20Detection.ipynb) contains the complete workflow, including data preprocessing, model building, training, and evaluation.

---

## 📂 Repository Contents
- `Brain Tumor Detection.ipynb` — Main Jupyter notebook with code and experiments.
- `convnet_architecture.jpg` — Visualization of the CNN architecture used.
- `Accuracy.PNG` — Model training accuracy graph.

---

## 🧠 Model Architecture
The CNN model consists of multiple convolutional, pooling, and fully connected layers, designed to classify MRI scans into tumor or non-tumor categories.

<p align="center">
  <img src="./convnet_architecture.jpg" alt="CNN Architecture" width="600">
</p>

---

## 📊 Training Accuracy
Below is the training accuracy curve obtained during model training:

<p align="center">
  <img src="./Accuracy.PNG" alt="Accuracy Graph" width="600">
</p>

---

## 🚀 How to Run
1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/brain-tumor-detection.git
   cd brain-tumor-detection
Open the Jupyter notebook:

bash
Copy code
jupyter notebook "Brain Tumor Detection.ipynb"
Run all cells to train the CNN model and evaluate results.

⚙️ Requirements
Python 3.x

TensorFlow / Keras

NumPy

Matplotlib

scikit-learn

Jupyter Notebook

Install dependencies:

bash
Copy code
pip install tensorflow numpy matplotlib scikit-learn jupyter
📌 Results
The CNN achieved promising accuracy on the validation dataset.

Visualization of accuracy and loss trends is included in the notebook.
