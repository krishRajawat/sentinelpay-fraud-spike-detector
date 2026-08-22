# sentinelpay-fraud-spike-detector
AI-powered fraud-spike detector for transactional risk — built for Razorpay AI Builder Internship 2026
# 🛡️ SentinelPay — Fraud-Spike Detector for Transactional Risk

**Electrical Engineer by training ⚡ | AI Specialist by passion 🤖**

Built for the **Razorpay AI Builder Internship 2026 — Track 02: AI Risk Manager**

## The Problem
AI-enabled fraud is rising fast across Indian BFSI, and rare fraud events get
buried under a majority of legitimate transactions — standard classifiers
default to "predict normal" and miss the signal that actually costs merchants
money.

## The Solution
SentinelPay is a Gradient Boosting–based fraud-spike detector that scores
transactions in real time using behavioral risk signals — amount deviation,
transaction velocity, device recognition, geo consistency, and merchant risk
— prioritizing **recall** over raw accuracy so genuine risk isn't missed.

**Defense-only by design** — the system flags transactions for review /
step-up verification. It does not auto-block, auto-reverse, or take any
offense-capable action on live transactions.

## How It Works
1. Synthetic transaction data is generated with realistic fraud-signal rules
2. A Gradient Boosting Classifier is trained on 6 behavioral features
3. Live transactions are scored interactively via sliders (Colab widgets)
4. Precision, recall, and false-positive cost are reported on a held-out test set

## Metrics (Held-Out Test Set)
Run the notebook to see live precision/recall/false-positive numbers —
printed explicitly per the track's "honest metrics" requirement.

## Tech Stack
Python, Pandas, NumPy, Scikit-Learn, Matplotlib, Seaborn

## Run It Yourself
Open `sentinelpay_fraud_spike_detector.ipynb` in Google Colab, run Cell 1,
then Cell 2 to interact with the live risk scorer.

## Author
**Krish Rajawat** — B.Tech Electrical Engineering, MITS Gwalior
[GitHub](https://github.com/krishRajawat) | [LinkedIn](https://www.linkedin.com/in/krish-rajawat-544a49366) | kingsmantech082@gmail.com
