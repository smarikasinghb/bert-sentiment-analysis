# Sentiment Analysis using Comments and Emojis
A hybrid sentiment analysis system that classifies text as **Positive, Negative, or Neutral** by combining classical machine learning, transformer-based deep learning, and emoji-based sentiment features. Built with a real-time **Streamlit** web interface.

## Overview
Social media text often carries sentiment through both words and emojis. This project combines:
- **TF-IDF + Logistic Regression** (baseline ML classifier)
- **Pre-trained BERT** (Multilingual Transformer) for context-aware sentiment classification
- **Emoji sentiment scoring** to capture emotional cues beyond plain text

Users can enter a comment, choose a prediction model (ML or BERT), and get instant sentiment predictions with confidence scores.

## Features
- Real-time sentiment prediction via Streamlit interface
- Dual model comparison: TF-IDF + Logistic Regression vs. BERT
- Emoji-based sentiment scoring (positive/negative/total/score)
- Confidence percentage for BERT predictions
- Modular pipeline: preprocessing → feature extraction → modeling → prediction

## Results
| Metric | Score |
|---|---|
| Accuracy | 78.55% |
| Precision | 0.7488 |
| Recall | 0.8681 |
| F1 Score | 0.8041 |

BERT (multilingual transformer) used alongside for context-aware predictions with per-prediction confidence scores.

## Tech Stack
- Python
- scikit-learn (TF-IDF, Logistic Regression)
- Hugging Face Transformers (BERT)
- PyTorch
- Streamlit

## How It Works
1. **Text Preprocessing** — cleaning and normalizing input text
2. **Feature Extraction** — TF-IDF vectorization for ML model; tokenization for BERT
3. **Modeling** — Logistic Regression baseline + pre-trained BERT for deep contextual analysis
4. **Emoji Analysis** — separate scoring module for emoji-based sentiment
5. **Prediction Interface** — Streamlit app for real-time results

## Future Improvements
- Fine-tune BERT on a custom dataset
- Add emotion detection (happiness, sadness, anger)
- Sarcasm and contextual sentiment detection
- Multilingual support
- REST API for third-party integration
- Live social media feed integration (Twitter, Instagram)
- Cloud deployment

## Author
Smarika Bhadauria — B.Tech Artificial Intelligence
