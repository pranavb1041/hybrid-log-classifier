<div align="center">

# ⚡ Hybrid Log Classification API

**An end-to-end log classification microservice built with FastAPI that routes system logs through a 3-tier hybrid pipeline (`Regex → BERT + Logistic Regression → LLM`) to optimize speed, accuracy, and API token costs.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-0.115.6-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.6.0-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![HuggingFace](https://img.shields.io/badge/Sentence_Transformers-MiniLM--L6--v2-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![Groq](https://img.shields.io/badge/LLM-DeepSeek_R1_70B-F55036?style=for-the-badge)

</div>

---

## 🏗️ System Architecture

<div align="center">
  <img src="resources/arch.png" alt="Hybrid Log Classification Architecture" width="750"/>
</div>

---

## 💡 Why Hybrid Classification?

> Sending high-volume system logs directly to an LLM API is **slow and expensive**. This service optimizes both **cost and latency** by routing each log based on pattern complexity and available training data:

- 🔹 **Tier 1 — Regex Engine (`processor_regex.py`)**  
  Instantly classifies predictable, fixed patterns (discovered via **DBSCAN clustering** with `eps=0.2`, cosine distance) at **zero API cost**.
- 🔹 **Tier 2 — BERT + Logistic Regression (`processor_bert.py`)**  
  Uses `all-MiniLM-L6-v2` embeddings with a serialized Logistic Regression classifier (`models/log_classifier.joblib`) for complex patterns. Predictions with max probability `< 0.5` are flagged as `"Unclassified"`.
- 🔹 **Tier 3 — LLM Fallback (`processor_llm.py`)**  
  Routes low-sample sources (`LegacyCRM`) to **`deepseek-r1-distill-llama-70b`** via Groq to classify rare categories (`Workflow Error`, `Deprecation Warning`) using XML-tag extraction (`<category>...</category>`).

---

## 📊 Model & Pipeline Performance

Evaluated on **2,410** labeled logs (`training/dataset/synthetic_logs.csv`):

| Tier | Classifier | Logs Handled | Share | Impact |
| :---: | :--- | :---: | :---: | :--- |
| **1** | Regex | 500 | ~20.7% | Zero ML/API overhead |
| **2** | BERT + Logistic Regression | 1,903 | ~79.0% | **99% accuracy** (571 test samples) |
| **3** | LLM (`deepseek-r1-distill-llama-70b`) | 7 | ~0.3% | **>99% reduction** in LLM API calls |

### 🎯 Tier 2 Classification Report (30% Held-Out Test Split)

| Category | Precision | Recall | F1-Score | Support |
| :--- | :---: | :---: | :---: | :---: |
| `HTTP Status` | 1.00 | 1.00 | 1.00 | 304 |
| `Security Alert` | 1.00 | 0.99 | 1.00 | 123 |
| `Resource Usage` | 1.00 | 1.00 | 1.00 | 49 |
| `Critical Error` | 0.91 | 1.00 | 0.95 | 48 |
| `Error` | 0.98 | 0.89 | 0.93 | 47 |
| **Overall Accuracy** | **—** | **—** | **0.99** | **571** |

---

## 🛠️ Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend & API** | `FastAPI`, `Uvicorn` |
| **ML & NLP** | `Sentence-Transformers` (`all-MiniLM-L6-v2`), `Scikit-learn` (Logistic Regression, DBSCAN), `Joblib` |
| **LLM Inference** | `Groq API` (`deepseek-r1-distill-llama-70b`) |
| **Data Processing** | `Pandas`, Python `re` |

---

## 📁 Project Structure

```text
├── models/
│   └── log_classifier.joblib      # Trained Logistic Regression model (sklearn 1.6.0)
├── resources/
│   ├── arch.png                   # System architecture diagram
│   ├── test.csv                   # Sample input CSV
│   └── output.csv                 # Sample classified output
├── training/
│   ├── dataset/
│   │   └── synthetic_logs.csv     # Labeled training dataset (2,410 rows)
│   └── log_classification.ipynb   # DBSCAN clustering & model training notebook
├── classify.py                    # Core hybrid routing logic
├── processor_regex.py             # Tier 1: Regex pattern matcher
├── processor_bert.py              # Tier 2: BERT embeddings + LR classifier
├── processor_llm.py               # Tier 3: Groq DeepSeek R1 LLM classifier
├── server.py                      # FastAPI POST /classify/ endpoint
├── .env.example                   # Environment variable template
└── requirements.txt               # Python dependencies
```

---

## 🚀 Quick Start

**1. Clone the repository**
```bash
git clone https://github.com/pranavb1041/hybrid-log-classifier.git
cd hybrid-log-classifier
```

**2. Install dependencies**
```bash
pip install -r requirements.txt
```

**3. Configure environment variables**  
Copy `.env.example` to `.env` and add your Groq API key:
```text
GROQ_API_KEY=your_groq_api_key_here
```

**4. Start the FastAPI server**
```bash
uvicorn server:app --reload
```
> Open `http://127.0.0.1:8000/docs` to test with the interactive Swagger UI.

**5. Classify a CSV**  
Send a `POST` request to `/classify/` with a CSV file containing `source` and `log_message` columns (see `resources/test.csv`). The API returns a CSV with an added `target_label` column.

---

<div align="center">
  <sub>Built by <a href="https://github.com/pranavb1041">Pranav B</a></sub>
</div>
