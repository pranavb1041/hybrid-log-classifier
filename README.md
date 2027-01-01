# Hybrid Log Classification API

An end-to-end log classification microservice built with FastAPI that routes system logs through a 3-tier hybrid pipeline (Regex -> Sentence Transformer + Logistic Regression -> LLM) to balance speed, accuracy, and API token costs.

![Architecture Diagram](resources/arch.png)

## Why Hybrid Classification?
Sending high-volume system logs directly to an LLM API is slow and costly. This service optimizes performance by routing each log based on pattern complexity and available training data:
1. Regex Engine (processor_regex.py): Instantly classifies predictable, fixed patterns (discovered via DBSCAN clustering with eps=0.2, cosine distance) at zero API cost.
2. BERT + Logistic Regression (processor_bert.py): Uses all-MiniLM-L6-v2 embeddings with a serialized Logistic Regression classifier (models/log_classifier.joblib) for complex patterns. Predictions with max probability < 0.5 are flagged as "Unclassified".
3. LLM Fallback (processor_llm.py): Routes low-sample sources (LegacyCRM) to deepseek-r1-distill-llama-70b via Groq to classify rare categories (Workflow Error, Deprecation Warning) using XML-tag extraction (<category>...</category>).

## Model & Pipeline Performance
Evaluated on 2,410 labeled logs (training/dataset/synthetic_logs.csv):
- Tier 1 (Regex): 500 logs (~20.7%) resolved instantly with zero ML/API overhead.
- Tier 2 (BERT + Logistic Regression): 1,903 logs (~79.0%) classified with 99% accuracy on a 30% held-out test split (571 samples):
  - HTTP Status (304): 1.00 Precision / 1.00 Recall / 1.00 F1
  - Security Alert (123): 1.00 Precision / 0.99 Recall / 1.00 F1
  - Resource Usage (49): 1.00 Precision / 1.00 Recall / 1.00 F1
  - Critical Error (48): 0.91 Precision / 1.00 Recall / 0.95 F1
  - Error (47): 0.98 Precision / 0.89 Recall / 0.93 F1
- Tier 3 (LLM): Only 7 logs (~0.3%) from LegacyCRM (Workflow Error, Deprecation Warning) require LLM calls—cutting LLM API usage by >99% compared to an LLM-only pipeline.

## Tech Stack
- Backend: FastAPI, Uvicorn
- ML / NLP: Sentence-Transformers (all-MiniLM-L6-v2), Scikit-learn (Logistic Regression, DBSCAN), Joblib
- LLM: Groq API (deepseek-r1-distill-llama-70b)
- Data Handling: Pandas, Python re

## Project Structure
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

## Quick Start

1. Clone the repository
   git clone https://github.com/pranavb1041/hybrid-log-classifier.git
   cd hybrid-log-classifier

2. Install dependencies
   pip install -r requirements.txt

3. Configure environment variables
   Copy .env.example to .env and add your Groq API key:
   GROQ_API_KEY=your_groq_api_key_here

4. Start the FastAPI server
   uvicorn server:app --reload

   Open http://127.0.0.1:8000/docs for the interactive Swagger UI.

5. Classify a CSV
   Send a POST request to /classify/ with a CSV file containing source and log_message columns (sample in resources/test.csv). The API returns a CSV with an added target_label column.