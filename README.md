# BrainTumorPrediction
# Cancer Diagnosis Prediction using Machine Learning

## 📌 Project Overview
This project uses Machine Learning classification algorithms to predict whether a tumor diagnosis is Benign or Malignant based on numerical tumor characteristics.

## 🎯 Project Objectives
- Analyze and preprocess the dataset.
- Train and compare multiple machine learning algorithms.
- Evaluate model performance using cross-validation.
- Apply feature scaling to improve model performance.
- Save the trained Support Vector Classifier (SVC) model.

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Joblib

## 📊 Dataset
The dataset contains 569 records and 30 numerical tumor-related features, along with a diagnosis column.

- M = Malignant
- B = Benign

Features include radius, texture, perimeter, area, smoothness, compactness, and other measurements.

## 🤖 Machine Learning Algorithms
The project compares the following algorithms:

1. Decision Tree Classifier
2. Support Vector Machine (SVM)
3. Gaussian Naive Bayes
4. K-Nearest Neighbors (KNN)

StandardScaler is also used for feature scaling.

## 📈 Model Evaluation
The project uses:
- K-Fold Cross Validation
- Accuracy Score
- Confusion Matrix
- Classification Performance Comparison

## 📂 Project Structure

```text
CancerDiagnosisPrediction/
│
├── BrainTumorData.csv
├── ML Project_BrainTumorPrediction.py
├── finalized_BrainTumor_model.sav
└── README.md
```

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/mnvndr/BrainTumorPrediction.git
```

Navigate to the project directory:

```bash
cd BrainTumorPrediction
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn joblib
```

## ▶️ How to Run

Execute the Python file:

```bash
python "ML Project_BrainTumorPrediction.py"
```

The script performs data analysis, model training, evaluation, visualization, and saves the trained model.

## ⚠️ Disclaimer
This project is intended for educational and research purposes only. It is not a medical diagnostic tool and should not be used for clinical decisions.

## 👨‍💻 Author
GitHub: https://github.com/mnvndr

