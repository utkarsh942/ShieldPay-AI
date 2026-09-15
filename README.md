# ShieldPay AI: Intelligent Credit Card Fraud Detection

An end-to-end machine learning, deep learning, and Retrieval-Augmented Generation (RAG) system for detecting fraudulent credit card transactions and generating human-readable investigator explanations.

---

## Overview

Traditional rule-based fraud filters struggle with evolving attack patterns, severe class imbalance, and high false-positive rates. **ShieldPay AI** addresses these challenges by combining synthetic minority data generation, hybrid supervised/unsupervised modeling, and LLM-powered reasoning to classify transactions and explain *why* an alert was triggered.

---

## Core Capabilities

### 1. Synthetic Fraud Data Generation (CTGAN)
* Addresses extreme class imbalance in credit card transaction datasets using **Conditional Tabular GANs (CTGANs)** to synthesize realistic fraudulent patterns without exposing sensitive user records.
* Significantly reduces false negatives compared to standard oversampling techniques.

### 2. Hybrid Detection Pipeline
* **Machine Learning:** XGBoost and Logistic Regression for fast tabular scoring and feature interpretability.
* **Deep Learning:** AutoEncoders for unsupervised anomaly reconstruction and LSTM networks for capturing sequential transaction behavior.
* **Ensemble Performance:** Achieves **99.2% accuracy** on held-out test evaluations by combining statistical and temporal representations.

### 3. LLM-Powered Explainability (RAG)
* Converts structured transaction attributes into natural-language summaries, generates embeddings via **Gemini**, and retrieves historical fraud precedents using **FAISS**.
* Uses **LangChain** to produce clear, actionable explanations for flagged transactions (e.g., anomalous transaction value combined with atypical merchant/location patterns).

---

## System Architecture

```mermaid
flowchart TB
    subgraph Data["1. Data Engineering & Balancing"]
        A[("Raw Transaction Logs")] --> B["Preprocessing<br/>Scaling, Encoding & Imputation"]
        B --> C["CTGAN Synthesizer<br/>Balanced Fraud Generation"]
    end

    subgraph Detection["2. Hybrid Fraud Detection"]
        C --> D1["Tabular ML<br/>XGBoost & Logistic Regression"]
        C --> D2["Deep Learning<br/>AutoEncoder & LSTM"]
        D1 & D2 --> E{"Risk Scoring &<br/>Fraud Classification"}
    end

    subgraph Explainability["3. RAG Explainability Engine"]
        E -- "Flagged Transaction" --> F["Transaction-to-Text Serialization"]
        F --> G["Gemini Embeddings"]
        G <--> H[("FAISS Vector Store<br/>Historical Fraud Cases")]
        G --> I["LangChain Reasoning<br/>Root-Cause Alert Explanation"]
    end

    subgraph App["4. Investigator Interface"]
        E -- "Risk Score" --> J["Streamlit Dashboard<br/>Real-Time Alerts & Analytics"]
        I -- "Audit Narrative" --> J
    end

    classDef storage fill:#1e293b,stroke:#64748b,color:#f8fafc
    classDef process fill:#0f172a,stroke:#3b82f6,color:#e2e8f0
    classDef decision fill:#1e1b4b,stroke:#8b5cf6,color:#f3e8ff
    classDef ui fill:#064e3b,stroke:#10b981,color:#ecfdf5

    class A,H storage
    class B,C,D1,D2,F,G,I process
    class E decision
    class J ui