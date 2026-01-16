# 📊 Aadhaar Enrolment → Biometric Response Lag Modelling  
### UIDAI Data Hackathon 2026  
**Domain:** Data Science, Time-Series Analytics, Machine Learning, Public Policy  

---

## 🔍 Abstract

Aadhaar enrolment and biometric updates are core operational processes of India’s digital identity infrastructure. While enrolment growth is actively monitored, biometric update surges often lead to sudden congestion due to lack of predictive planning.

This project models the Aadhaar ecosystem as a **dynamic system with temporal response delay**, quantifying how long after enrolment the biometric update demand emerges, and how this delay varies across Indian states. Using time-series cross-correlation and unsupervised machine learning, we estimate state-wise response lags and classify regions into operational response clusters, enabling **predictive and proactive service planning** for UIDAI.

---

## 🎯 Problem Statement

Current monitoring systems treat Aadhaar enrolment and biometric updates as independent time series. However, enrolment acts as a *leading indicator* for future biometric demand due to:

- KYC linking
- Policy-driven revalidation
- Usage-induced corrections
- Age-transition updates

Key questions addressed:

1. What is the average time lag between enrolment and biometric update demand?
2. Does this lag differ across states?
3. Can states be grouped into fast, medium, and slow response regimes?
4. How can this be used for advance infrastructure planning?

---

## 🧠 Conceptual Framework

Enrolment Surge (t) → System Inertia → Biometric Update Surge (t + lag)

Biometric(t) = f(Enrolment(t − k)), where k is the system response lag in months.

---

## 🗂 Datasets Used (UIDAI Open Government Data)

### Aadhaar Enrolment Dataset
Columns:
- date
- state
- age_5_17
- age_18_greater

### Aadhaar Biometric Update Dataset
Columns:
- date
- state
- bio_age_5_17
- bio_age_17_

---

## 🔧 Methodology

### Data Engineering
- Combined multiple CSV parts
- Standardised state names
- Converted dates to monthly periods
- Aggregated at State × Month level

### Time-Lag Estimation
- Cross-correlation between enrolment and biometric updates
- Lag range: 0–12 months
- Best lag = maximum correlation

### Machine Learning
- Features: Lag, Correlation
- Algorithm: K-Means (k=3)
- Clusters: Fast, Moderate, Delayed response states

---

## 🤖 Machine Learning Component

Fast Response: Immediate scaling  
Moderate Response: 2–3 month preparation window  
Delayed Response: Scheduled mass update drives  

---

## 📈 Visual Analytics

- India-level time series
- Lag–correlation curves
- State-wise lag bar charts
- K-Means cluster scatter plot

---

## 🏛 Impact & Applicability

### For UIDAI
- Predict biometric congestion months in advance
- Proactive deployment of Aadhaar centres, staff, and devices
- State-specific infrastructure planning

### For Citizens
- Reduced waiting times
- Faster KYC and authentication
- Improved service availability

---

## 📁 Repository Structure

UIDAI-Aadhaar-Lag-Analysis/
│
├── data/
├── results/
├── figures/
├── aadhaar_lag_analysis.ipynb
└── README.md

---

## ▶ How to Run

pip install pandas numpy matplotlib scikit-learn

Open and run aadhaar_lag_analysis.ipynb

---

## 🧪 Original Contribution

This project introduces time-lag based system dynamics modelling and ML clustering for Aadhaar operations, transforming descriptive statistics into a predictive governance tool.

---

## 📌 One-Line Summary

This project converts Aadhaar enrolment trends into a predictive early-warning system for biometric service demand using time-series lag analysis and machine learning.
