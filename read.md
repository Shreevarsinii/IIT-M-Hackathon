# 🚀 GenAI-Driven Data Quality Scoring Agent

## 📌 Overview
Payment and loan systems generate large volumes of transactional data every day.  
However, this data often contains missing values, inconsistencies, and logical errors, which lead to unreliable analytics and increased operational and regulatory risk.

This project presents a **GenAI-driven, agentic data quality scoring system** that automatically evaluates dataset quality, generates explainable scores, and provides actionable insights — all while maintaining privacy and governance.

---

## 🎯 Problem Statement
There is currently no universal and explainable way to objectively measure data quality across datasets using standard dimensions such as **completeness, validity, consistency, timeliness, and uniqueness**.

Manual and rule-based approaches:
- Do not scale well  
- Lack transparency  
- Require technical expertise  

This project addresses that gap by introducing an **intelligent, explainable, and privacy-first data quality agent**.

---

## 💡 Proposed Solution
We propose an **Agentic AI-based Data Quality Scoring (DQS) system** that:

- Accepts any tabular dataset (CSV)  
- Automatically identifies relevant data quality dimensions  
- Computes dimension-wise and overall quality scores  
- Explains data quality issues in simple language  
- Provides actionable recommendations for improvement  
- Ensures privacy by storing only metadata and scores  

---

## 🌟 Key Novelty
- **Agentic AI-Driven Scoring** – The agent autonomously decides what quality checks to run  
- **Automatic Dimension Identification** – No manual configuration required  
- **Explainable DQS** – Human-readable explanations instead of black-box scores  
- **Context-Aware Insights** – Links issues to business and regulatory impact  
- **Privacy-First Design** – No raw data storage, only metadata and scores  

---

## 📊 Dataset Description
- **Type:** Synthetic tabular dataset  
- **Domain:** Payment transactions and loan EMI records  
- **Size:** 500–1000 records  
- **Format:** CSV  
- **Design Characteristics:**
  - Each row represents one financial transaction  
  - Loan EMI details are included for loan-related payments  
  - 80% of records contain valid data  
  - 20% of records contain intentional data quality issues  

The dataset includes realistic issues such as missing values, invalid entries, duplicate identifiers, and date inconsistencies to effectively evaluate data quality scoring.

---

## 🔍 Data Quality Dimensions Evaluated
- **Completeness** – Detects missing or null values  
- **Validity** – Identifies invalid values (negative amounts, wrong formats)  
- **Consistency** – Checks logical relationships across fields  
- **Timeliness** – Verifies correct ordering of date and time fields  
- **Uniqueness** – Detects duplicate identifiers  

Each dimension is scored independently and combined into a **composite Data Quality Score (DQS)**.

---

## 🧠 How the Agent Works
1. Securely ingests the input dataset  
2. Profiles columns and detects data types  
3. Automatically identifies applicable data quality dimensions  
4. Executes relevant quality checks  
5. Computes dimension-wise scores  
6. Aggregates scores into a final DQS  
7. Generates explanations and improvement recommendations  

---

## 🧪 Example Insights Generated
- “KYC status is missing in multiple records, impacting regulatory readiness.”  
- “Loan EMI amount exceeds principal in some transactions, indicating data inconsistency.”  
- “Settlement timestamps occur before transaction timestamps, affecting timeliness.”  

---

## 🛡️ Privacy & Governance
- Fully synthetic dataset  
- No personally identifiable information (PII)  
- No raw data stored after processing  
- Only metadata and scoring outputs are retained  

---

## 🧰 Tech Stack
- Python  
- Pandas  
- NumPy  
- (Optional) Streamlit for visualization  

---

## 📁 Repository Structure
```text
├── data/
│   └── synthetic_payment_loan_dataset.csv
├── src/
│   ├── data_quality_engine.py
│   ├── scoring_logic.py
│   └── explanation_generator.py
├── README.md
└── requirements.txt
