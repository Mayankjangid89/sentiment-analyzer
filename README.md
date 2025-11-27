<div align="center">

# 🎯 Gen Z & Hinglish Sentiment Analyzer
### *Decoding the Language of the Internet*

[![Streamlit App](https://static.streamlit.io/badges/streamlit_badge_black_white.svg)](https://streamlit.io/)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python)
![NLP](https://img.shields.io/badge/NLP-Hybrid-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Active-success?style=for-the-badge)

<p align="center">
  <b>A Next-Generation NLP Tool</b> designed to accurately interpret sentiment in <b>Hinglish</b> (Hindi–English code-mixed) product reviews and modern <b>Gen Z slang</b>, addressing a major gap in traditional NLP systems.
</p>

</div>

---

## 📌 Overview

Traditional sentiment analysis tools often fail when confronted with non-standard spellings, hybrid linguistic patterns, and rapidly evolving slang (e.g., *"This product slaps"* or *"Bilkul bakwas quality"*).

**Sentiment Analyzer** bridges this gap using a **hybrid lexicon-based engine** wrapped in a futuristic **Glassmorphism UI**.

### 🚀 What makes this special?
- **Hinglish Capable:** Understands mixed Hindi + English syntax.
- **Gen Z Native:** Detects slang like *slaps, bussin, W, mid, cringe*.
- **Context Aware:** Handles negations (*nahi, not, mat*) and intensifiers (*boht, hella, crazy*).

---

## ✨ Key Features

### 🔮 1. Hybrid Sentiment Engine
Our proprietary formula combines distinct NLP methods for maximum accuracy:
> **Formula:** `(80% Custom Hinglish/Slang Lexicon) + (20% TextBlob Polarity)`

- **Custom Lexicons:** Tailored for Indian e-commerce contexts.
- **Intensifiers:** Weights words like *boht, bilkul, ultra* to adjust scoring.
- **Negation Handling:** Smart detection of sentiment reversal.

### 🎭 2. Emotion Detection
Identifies 4 core emotions beyond simple polarity:
| 😊 Joy | 😞 Sadness | 😡 Anger | 🤩 Excitement |
| :---: | :---: | :---: | :---: |

### 🧃 3. Futuristic UI
Built with Streamlit and injected Tailwind CSS:
- **Glassmorphism:** Translucent cards and neon accents.
- **Liquid Backgrounds:** Animated blobs for a modern feel.
- **Visuals:** Radar charts, confidence gauges, and trend lines.

### 📊 4. Advanced Analytics
- **Radar Charts:** Visualize Polarity, Confidence, Subjectivity, and Slang Density.
- **Session Tracking:** Monitor sentiment trends over time.
- **Export:** Download your analysis history as `.csv`.

---

## 🛠️ Tech Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | Streamlit + Tailwind CSS (Injected) |
| **NLP Engine** | TextBlob + Custom Hinglish & GenZ Lexicons |
| **Visualization** | Plotly (Gauge, Radar, Line Charts) |
| **Data Handling** | NumPy, Pandas |
| **Programming** | Python 3.8+ |

---

## 📂 Project Structure

```bash
📁 sentiment-analyzer/
 ├── app.py              # Main application logic
 ├── requirements.txt    # Project dependencies
 └── README.md           # Documentation