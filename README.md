# 💬 Sentiment Analysis App Using ML - Review Sentiment Classifier

[![Python](https://img.shields.io/badge/Python-3.11-blue.svg)](https://www.python.org/)
[![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-FF4B4B.svg)](https://streamlit.io/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-ML%20Model-F7931E.svg)](https://scikit-learn.org/)
[![NLTK](https://img.shields.io/badge/NLTK-NLP-008080.svg)](https://www.nltk.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

**Sentiment Analysis App Using ML** is a machine learning-based web application built with **Streamlit** that classifies user-entered text reviews as **Positive** or **Negative**. The app is powered by a pretrained model and vectorizer, with all text preprocessing handled by an NLTK-based pipeline.

---

## ✨ Key Features

### 🎯 1. Sentiment Prediction
- Classifies any entered review as **Positive** or **Negative** with a single click.
- Loads the pretrained classifier and vectorizer from `model.pkl` and `vectorizer.pkl`.

### ⚡ 2. NLP Text Preprocessing
- Lowercases input and removes special characters using regex.
- Tokenizes text, removes English stopwords, and applies **PorterStemmer** stemming.

### 🔍 3. Pretrained Model & Vectorizer
- Serialized model and vectorizer loaded via Python's `pickle` module.
- Enables instant predictions without retraining.

### 📊 4. Streamlit Interface
- Simple text input field and a "Predict" button for easy interaction.
- Displays the entered review and the predicted sentiment inline.

### 🧪 5. Dev Container Support
- Includes a `.devcontainer` configuration for GitHub Codespaces and VS Code.
- Automatically installs requirements and launches the Streamlit server on port 8501.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[User Review Text] --> B[NLTK Preprocessing Pipeline]
    B --> C[Vectorizer - vectorizer.pkl]
    C --> D[ML Model - model.pkl]
    D --> E[Sentiment Prediction]
    E --> F[Streamlit Web Interface]
    F --> G[Positive or Negative Result]
```

---

## 🛠️ Technology Stack

### Backend / Core
- **Machine Learning**: scikit-learn
- **Programming Language**: Python 3.11

### Data & Processing
- **NLP**: NLTK (tokenization, stopwords, PorterStemmer)
- **Model Persistence**: pickle

### Frontend / Interface
- **Web Framework**: Streamlit

---

## 🚀 Getting Started

### Prerequisites
- **Python**: 3.x

### 1. Repository Setup
```bash
git clone https://github.com/MarwanAbdellah/Sentiment-Analysis-App-using-ML.git
cd Sentiment-Analysis-App-using-ML
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Run the App
```bash
streamlit run app.py
```

Alternatively, open the repository in a **Dev Container** (GitHub Codespaces or VS Code) and the app will launch automatically on port 8501.

---

## 📈 Results

> **Note:** Scores were not recorded when this model was trained, so there is no accuracy or F1 to report. The training code and data are not in this repository, so the saved model has not been evaluated.

---

## 🧪 Testing & Verification

There are no automated tests in this repository. To verify the app:

- Launch the Streamlit app and confirm the model and vectorizer load without errors.
- Enter a sample review (e.g., "This product is amazing!") and click "Predict".
- Confirm the result correctly shows whether the sentiment is **Positive** or **Negative**.

---

## 📁 Project Structure

```text
Sentiment-Analysis-App-using-ML/
├── app.py                          # Streamlit web application
├── helper.py                       # NLTK text preprocessing pipeline
├── model.pkl                       # Pretrained sentiment classifier
├── vectorizer.pkl                  # Pretrained text vectorizer
├── requirements.txt                # Python dependencies
├── .devcontainer/
│   └── devcontainer.json           # Dev container / Codespaces configuration
└── README.md
```

---

## 👤 Author

**Marwan Abdellah**
- **GitHub**: [@MarwanAbdellah](https://github.com/MarwanAbdellah)
- **LinkedIn**: [Marwan Abdellah](https://www.linkedin.com/in/marwan-abdellah/)

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.
