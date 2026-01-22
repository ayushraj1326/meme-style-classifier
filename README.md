# AI Meme Style Classifier

A beginner machine learning project that classifies meme captions into different humor styles using Natural Language Processing (NLP).
The model predicts whether a meme caption is **sarcastic, wholesome, or dark** based on text features.

This project was built to understand the NLP pipeline from text preprocessing to model evaluation.

---

## 📌 Project Overview

This project applies supervised text classification to predict the humor style of meme captions using:
- Meme caption text
- TF-IDF vectorization
- Machine learning classification models

The output is a predicted meme style label.

---

## 🔧 Techniques Used
- Text preprocessing and cleaning
- TF-IDF Vectorization
- Machine Learning Classification
- Train-Test Split
- Evaluation Metrics
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix Analysis

---

📂 Files in This Repo
- `model.ipynb` — Main NLP notebook
- `meme-dataset.csv` — Custom dataset with meme captions and labels
- `README.md` — Project documentation
- `.gitignore`

---

## 🚀 How to Run

### 1. Clone the repo

```bash
git clone https://github.com/ayushraj1326/mess-menu-rating-predictor.git
cd mess-menu-rating-predictor
```
## 2. Install dependencies
```
pip install scikit-learn pandas matplotlib
```
## 🧠 How the Model Works
1.	Convert meme captions into numerical vectors using TF-IDF
2.	Train a machine learning classifier on labeled meme styles
3.	Evaluate the model using accuracy and classification metrics
4.	Predict meme style for new captions

## ✨ Future Improvements
- Increase dataset size for better accuracy
- Add more meme categories (cringe, political, relatable, etc.)
- Build a web app using Streamlit
- Use deep learning models for better text understanding
- Add meme image-based classification
