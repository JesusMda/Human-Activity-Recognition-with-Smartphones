# Human Activity Recognition with Smartphones

This project implements a **recurrent neural network (Bidirectional LSTM)** to recognize human activities from smartphone sensor data.  
The dataset contains signals from the **accelerometer and gyroscope** of Samsung Galaxy S smartphones, labeled across **6 different activities**.

---

## 📂 Dataset

The data come from the [Human Activity Recognition Using Smartphones dataset](https://www.kaggle.com/datasets/uciml/human-activity-recognition-with-smartphones).

- **Train set:** 7,352 samples  
- **Test set:** 2,947 samples  
- **Features:** 561 numeric variables extracted from time and frequency domains  
- **Activities:**  
  - LAYING  
  - SITTING  
  - STANDING  
  - WALKING  
  - WALKING_DOWNSTAIRS  
  - WALKING_UPSTAIRS  

Each observation represents a 2.56s window of sensor readings sampled at 50 Hz.

---

## 🧠 Model Overview

A **Bidirectional LSTM** model was trained to classify each observation into one of six activities.

**Model architecture:**

| Layer | Details |
|-------|----------|
| Input | (1, 561) |
| Bidirectional LSTM | 64 units |
| Dropout | 0.3 |
| Dense | 64 units, ReLU |
| Dropout | 0.2 |
| Output | 6 units, Softmax |

**Training details:**
- Optimizer: `Adam (lr=1e-3)`
- Loss: `Sparse Categorical Crossentropy`
- Batch size: `32`
- Epochs: `20`
- EarlyStopping, ModelCheckpoint, and ReduceLROnPlateau callbacks

---

## 📈 Results

| Metric | Value |
|:-------|:------:|
| Test Accuracy | **94.9%** |
| Validation Accuracy | 98.7% |
| Validation Loss | 0.0411 |

**Classification Report:**
| Class | Precision | Recall | F1-score |
|:------|:-----------:|:--------:|:---------:|
| LAYING | 0.996 | 0.987 | 0.992 |
| SITTING | 0.945 | 0.902 | 0.923 |
| STANDING | 0.907 | 0.951 | 0.928 |
| WALKING | 0.958 | 0.968 | 0.963 |
| WALKING_DOWNSTAIRS | 0.985 | 0.917 | 0.949 |
| WALKING_UPSTAIRS | 0.915 | 0.964 | 0.939 |

---

## 🔍 Error Analysis

The model performs well overall, but the confusion matrix reveals the most frequent misclassifications:

- **SITTING → STANDING:** 9.16%  
- **WALKING_DOWNSTAIRS → WALKING_UPSTAIRS:** 6.90%  
- **STANDING → SITTING:** 4.89%

These errors are reasonable since such activities produce similar sensor patterns.
