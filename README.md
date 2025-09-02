# AI-Sentiment-Analysis
BERT-based sentiment analysis for English text. Dataset sourced from Twitter, but the model works on general language input.
# Sentiment Analysis with BERT (English)

This project implements **sentiment analysis** using a fine-tuned **BERT model** for English text classification.  
Although the training dataset was collected from **Twitter**, the model can classify **general English text** as well.  

---

## 📌 Features
- Classifies English text into **positive / negative / neutral** sentiment.
- Uses **BERT** (Transformers library).
- Includes a simple **Streamlit app** for user-friendly interaction.
- Preprocessing and label encoding included.

---
## 🚀 Demo

You can try the app directly on Streamlit Cloud:  

👉 [Click here to run the app](https://moodmeter-hwibybk4f6qfxmdnek4tzt.streamlit.app)

Here is a screenshot of the app interface:
<img width="1251" height="754" alt="Screenshot 1447-03-10 at 8 43 26 AM" src="https://github.com/user-attachments/assets/6676d3c5-b0fc-4b57-a89a-1e2bea8e16a9" />

---
## 🚀 Usage

Run the Streamlit app:

```streamlit run app_sentiment_clean_sad.py```

---
## 📊 Example

Input:

```I really love this product, it works perfectly!```
Output:

```Sentiment: Positive```

---
## 📚 Technologies

- Python 🐍
- PyTorch & Transformers
- scikit-learn
- Streamlit
- Pandas & NumPy
