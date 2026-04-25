# 📰 Fake News Detection using Machine Learning

## 📌 Project Overview
This project aims to classify news articles as **Fake** or **Real** using Machine Learning and Natural Language Processing (NLP).  
It implements a complete ML pipeline including data preprocessing, feature extraction, model training, evaluation, and visualization.

---

## 🚀 Features
- Exploratory Data Analysis (EDA)  
- Handling missing values and duplicates  
- Text preprocessing (cleaning & normalization)  
- TF-IDF vectorization for text data  
- One Hot Encoding for categorical features (if present)  
- Multiple ML models:
  - Logistic Regression  
  - Random Forest  
  - Support Vector Machine (SVM)  
- Model comparison using accuracy  
- Graph visualization:
  - Accuracy comparison bar chart  
  - Confusion matrix  
- Evaluation metrics:
  - Classification metrics (Accuracy, Precision, Recall, F1-score)  
  - Regression metrics (MSE, RMSE, R², Adjusted R²)  
- Custom news prediction system  

---

## 🧠 Technologies Used
- Python  
- Pandas & NumPy  
- Scikit-learn  
- Matplotlib  

---

## 📂 Dataset
- Dataset used: `fake_or_real_news.csv`  
- Contains:
  - News text  
  - Labels (FAKE / REAL)  

---

## ⚙️ Project Workflow
1. Load dataset  
2. Perform EDA  
3. Handle missing and duplicate values  
4. Convert labels (FAKE → 0, REAL → 1)  
5. Clean text data  
6. Apply TF-IDF vectorization  
7. Apply One Hot Encoding (if categorical columns exist)  
8. Split data into training and testing sets  
9. Train multiple ML models  
10. Evaluate model performance  
11. Visualize results using graphs  
12. Predict custom news input  

---

## ▶️ How to Run the Project

### Step 1: Install Required Libraries
```bash
pip install pandas numpy scikit-learn matplotlib
