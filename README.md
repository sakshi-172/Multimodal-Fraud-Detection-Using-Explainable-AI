# 💳 Fraud Detection & Risk Analytics Using Explainable AI

A high-performance fraud detection system that combines **tabular, sequential, and graph-based learning** using XGBoost, BiLSTM, and GraphSAGE, with a late-fusion stacking model and SHAP-based explainability.

---

## 🚀 Overview

Financial fraud is complex and often hidden across multiple dimensions of data. This project introduces a **multimodal framework** that analyzes:

- 📊 Transaction-level features (Tabular)
- ⏳ Behavioral patterns (Sequential)
- 🌐 Network relationships (Graph)

These are combined using a **late-fusion stacking model** to improve detection accuracy and robustness.

---

## 🧠 Models Used

| Model        | Purpose                          |
|-------------|----------------------------------|
| XGBoost     | Tabular transaction analysis     |
| BiLSTM      | Sequential behavior modeling     |
| GraphSAGE   | Network-based fraud detection    |
| Logistic Regression | Fusion meta-learner     |

---

## 📂 Dataset

- **IBM AMLSim Dataset**
- ~1.3 million transactions
- Fraud rate: **0.13%**
- Includes:
  - transactions.csv
  - accounts.csv
  - alerts.csv

---

## ⚙️ Key Features

- 🔍 Multimodal data processing (tabular + sequence + graph)
- 🧠 Graph Neural Networks for fraud ring detection
- ⚖️ Class imbalance handling (undersampling + weighted loss)
- 📈 Late-fusion stacking architecture
- 🧾 Explainable AI using SHAP

---

## 📊 Results

| Model        | Accuracy | Precision | Recall | ROC-AUC |
|-------------|---------|----------|--------|--------|
| XGBoost     | 97.13%  | 0.9283   | 0.8663 | 0.9956 |
| BiLSTM      | 83.40%  | 0.5000   | 0.3125 | 0.7950 |
| GraphSAGE   | 100%    | 1.0000   | 1.0000 | 1.0000 |
| **Fusion Model** | **97.67%** | **0.9483** | **0.9016** | **0.9965** |

---

## 🔍 Explainability

- Integrated **SHAP (SHapley Additive Explanations)**
- Provides:
  - Global feature importance
  - Local transaction-level explanations

---

## 🛠️ Tech Stack

- Python
- PyTorch
- PyTorch Geometric
- XGBoost
- Scikit-learn
- SHAP
- NetworkX
- Pandas, NumPy

---

## 🧩 Architecture

<p align="center">
  <img src="architecture.png" alt="Multimodal Fraud Detection Architecture" width="100%"/>
</p>

---

### 🔍 Description

The system processes financial data in three parallel streams:

- **Tabular Branch (XGBoost):** Captures transaction-level anomalies  
- **Sequential Branch (BiLSTM):** Learns behavioral patterns over time  
- **Graph Branch (GraphSAGE):** Detects fraud rings using network structure  

All outputs are combined using a **late-fusion stacking model**, followed by **SHAP-based explainability**.

---

## 📌 Key Insights

- Graph-based learning is the **strongest signal** for fraud detection  
- Multimodal fusion improves recall significantly  
- Explainability is essential for real-world deployment  

---

## 🔮 Future Work

- Replace label-leakage features (Fraud Edge Ratio)
- Use Transformers for sequence modeling
- Apply GNNExplainer for graph interpretability
- Test on real-world financial datasets

---

## 👩‍💻 Authors

- Sakshi 

---
