# Spam Classifier using Naive Bayes

This project is a **simple text classification system** that detects spam messages using **Naive Bayes** and a **Bag-of-Words model**. The model is trained on the `spam.csv` dataset.

---

## Features
- Trains a **Multinomial Naive Bayes** classifier.
- Uses **CountVectorizer** to convert text into numerical features.
- Evaluates performance with:
  - **Accuracy**
  - **Confusion Matrix**
  - **Precision, Recall, F1-Score**
- Saves trained model and vectorizer using **pickle** for later use.
- Predicts **new messages** in real-time.

---

## Project Structure
