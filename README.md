# 🧠 Fake Review Detection using Machine Learning

## 📌 Overview
This project detects whether a product review is fake or real using Natural Language Processing (NLP) and Machine Learning.

The system converts text into numerical features using TF-IDF and applies machine learning models to classify reviews.

---

## 🎯 Objective
To build a system that can automatically identify fake and genuine reviews from text data.

---

## ⚙️ Workflow

1. Load dataset  
2. Clean text (remove special characters, stopwords)  
3. Apply stemming  
4. Convert text into numerical form using TF-IDF  
5. Train machine learning models  
6. Evaluate models  
7. Predict new reviews  

---

## 🤖 Machine Learning Models Used

- Logistic Regression  
- Naive Bayes  
- Random Forest  
- Linear Support Vector Machine (LinearSVC)  

---

## 🏆 Best Model Performance

- Best Model: Logistic Regression / Linear SVM  
- Accuracy: ~85%  

---

## 🛠️ Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- NLTK  
- TF-IDF Vectorizer  

---

## 🔍 How It Works

Input Review → Text Preprocessing → TF-IDF Vectorization → ML Model → Prediction (Fake / Real)

---

## 💻 Example

```python
predict_review("This product is amazing and very useful")