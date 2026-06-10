# 💳 Smart Credit Card Fraud Detection System

An end-to-end Machine Learning simulation framework designed to emulate a commercial bank's real-time transactional risk engine. This project focuses on handling extreme class imbalances natively present in financial security streaming data using **SMOTE (Synthetic Minority Over-sampling Technique)** and maps complex behavioral footprints using a **Random Forest Classifier**.

---

## 🚀 System Architecture Overview

Unlike basic consumer applications, this project models an internal, backend financial risk panel used by bank security analysts and automated compliance infrastructure. 

Instead of evaluating incoming transactions solely on monetary parameters, the core framework handles PCA-transformed structural location and velocity vectors ($V_1$ through $V_{28}$) alongside transaction volumes to determine real-time anomalous deviations.

### Key Functional Overrides Integrated:
* **Behavioral Network Mapping:** Evaluates deep device and geospatial fingerprint profiles.
* **Velocity Checks:** Dynamically triggers system-level fallbacks if transaction thresholds go violently out of bounds for standard user profiles.
* **Risk Score Visualization:** Computes dynamic probability outcomes rather than rigid binary decisions, returning actionable indicators.

---

## 📊 Dataset & The Imbalance Challenge

The underlying infrastructure uses the highly competitive Credit Card Fraud Detection benchmark dataset (comprising ~284,000 transactions). 

* **The Problem:** The raw historical transaction log contains only **492 fraudulent occurrences (0.172%)**. Standard models trained on this data learn to simply guess "Approved" every time to achieve 99.8% dummy accuracy while completely missing actual attacks.
* **The Solution:** Implemented **SMOTE resampling** inside the training pipeline. Synthetic oversampling builds mathematical interpolation vectors between rare fraud target clusters, allowing the **Random Forest Classifier** to maximize target recall rates.

---

## 🛠️ Tech Stack & Dependencies

* **Core Engine:** Python 3.10+
* **Data Engineering & Modeling:** `pandas`, `numpy`, `scikit-learn`, `IMBLEARN (SMOTE)`
* **Serialization/Storage:** `joblib`
* **Real-time Interface Panel:** `Streamlit`

---

## 🖥️ Live UI Performance Simulations

The interface evaluates operational compliance thresholds across distinct operational environments. Below are the execution parameters for testing:

### 1. Authorized Secure Transaction Simulation
* **Scenario Selected:** `Normal Local Purchase`
* **Result:** **Approved (0.00% Risk Score)**. Digital signatures, network parameters, and single-session volumes match regular baseline profiles smoothly.

### 2. Flagged Fraud/Anomalous Transaction Simulation
* **Scenario Selected:** `Suspicious Overseas Device Activity` / `High-Risk Online Merchant`
* **Result:** **Blocked (🚨 Transaction Blocked)**. The system isolates major shifts within the $V_1$ to $V_5$ spatial parameters, intercepting potential card cloning or remote takeover threats instantly before funds leave the account.

---

## 🔧 How to Run the App Locally

To clone the workspace and interact with the fraud detection engine locally, follow these direct execution steps:

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git](https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git)
   cd "credit_card_fraud detection"
