# SentinelPay – Fraud-Spike Detector for Transactional Risk 🛡️💳

![Python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python)
![Scikit--Learn](https://img.shields.io/badge/Scikit--Learn-1.3%2B-F7931E?logo=scikit-learn)
![Pandas](https://img.shields.io/badge/Pandas-2.0%2B-150458?logo=pandas)
![Google Colab](https://img.shields.io/badge/Google_Colab-Notebook-F9AB00?logo=googlecolab)

## 📝 Project Overview

**SentinelPay** is a defense-only fraud-spike detection engine built for the **Razorpay AI Builder Internship 2026 — Track 02: AI Risk Manager**. It addresses a core problem in transactional risk: genuine fraud is a rare minority against a majority of legitimate traffic, so models optimized purely for accuracy default to predicting "normal" and miss the cases that actually cost merchants money through fraud, returns, and chargebacks.

The system scores transactions in real time using behavioral risk signals — amount deviation, transaction velocity, device recognition, geo consistency, and merchant risk — and reports honest precision, recall, and false-positive cost on a held-out test set, rather than a single misleading accuracy number.

---

## 🛠️ System Architecture & Core Tech Stack

### 1. Risk Scoring Engine (Scikit-Learn)
* **Model:** **Gradient Boosting Classifier**, tuned to prioritize **recall over raw accuracy** — since a missed fraud case is costlier than a false alarm in this domain.
* **Feature Set:** Six behavioral signals — Amount Deviation, Transaction Velocity, Geo Mismatch, New Device, Hour of Day, Merchant Risk Score — designed to capture *interacting* fraud patterns rather than single-threshold triggers.
* **Synthetic Data Generation:** Layered, rule-based synthetic transaction data (NumPy) simulating realistic fraud-spike behavior for controlled, reproducible evaluation.

### 2. Interactive Scoring Interface (Colab Widgets)
* **Live Risk Input:** `@param` slider-driven form for entering transaction signals and instantly scoring risk — no separate frontend required for the prototype stage.
* **Diagnostic Visuals:** Confusion matrix heatmap, feature-importance ranking, and a live risk-meter bar rendered per scoring run.
* **Honest Metrics Output:** Explicit precision, recall, false-positive count, and false-positive cost impact printed on every evaluation — per the track's "honest metrics" requirement.

---

## ⚙️ Engineering Trade-Offs & Key Decisions

* **Recall-first optimization vs. accuracy:** Standard accuracy is misleading under class imbalance — a model predicting "legitimate" every time would still score high. SentinelPay is evaluated and tuned against precision/recall/false-positive cost instead, surfacing the trade-offs a real risk team would actually care about.
* **Layered synthetic fraud rules vs. single-threshold flags:** Rather than one obvious cutoff (e.g. "amount > X"), fraud labels are generated from *combinations* of signals (new device + velocity spike, geo mismatch + amount deviation), forcing the model to learn interacting patterns closer to real fraud behavior.
* **Defense-only scope:** The system outputs a risk score and a recommended action (flag for review / approve) but never auto-blocks or auto-reverses a transaction — keeping a human or downstream verification step in the loop, per the track's constraint that anything offense-capable is disqualified.
* **Colab-first prototyping:** Chosen for fast iteration and to keep the model, evaluation, and interactive demo in one reproducible, shareable artifact without added deployment overhead at prototype stage.

---

## 🚀 Setup and Usage

### Run in Google Colab
```bash
# 1. Open sentinelpay_fraud_spike_detector.ipynb in Google Colab
# 2. Run Cell 1 — trains the model and prints held-out test metrics
# 3. Run Cell 2 — adjust the sliders on the right panel to score a live transaction
```

### Local Setup (optional)
```bash
git clone https://github.com/krishRajawat/sentinelpay-fraud-spike-detector.git
cd sentinelpay-fraud-spike-detector
pip install pandas numpy scikit-learn matplotlib seaborn
jupyter notebook sentinelpay_fraud_spike_detector.ipynb
```

---

## 📊 Metrics

Precision, recall, false-positive count, and false-positive cost impact are computed on a held-out test set and printed at the end of Cell 1 on every run — see the notebook output for current figures.

---

### 👤 Author

**Krish Rajawat**
AI/ML Builder — B.Tech Electrical Engineering, MITS Gwalior
[GitHub](https://github.com/krishRajawat) | [LinkedIn](https://www.linkedin.com/in/krish-rajawat-544a49366) | kingsmantech082@gmail.com
