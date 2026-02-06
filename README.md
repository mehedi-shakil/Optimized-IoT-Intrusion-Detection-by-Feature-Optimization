# IoT Intrusion Detection via Multi-Stage Feature Optimization and Hybrid Deep Architectures (ToN-IoT, UNSW-NB15)

This repository contains reproducible notebooks for IoT/network intrusion detection experiments on two benchmark datasets: **ToN-IoT (Network Train-Test subset)** and **UNSW-NB15**. The primary contribution is a **multi-stage feature optimization pipeline** evaluated under multiple **CNN–RNN–Attention** architectures for both **binary** (Attack vs Normal) and **multi-class** attack classification.

---

## Datasets

### 1) ToN-IoT (Network Train-Test Dataset)
We use the commonly adopted **ToN-IoT Network Train-Test** subset with 43+ features and two labels: a binary label (normal vs attack) and a multi-class label (attack type). Total records: **461,043**, consisting of **300,000 normal** and **161,043 attack** flows. :contentReference[oaicite:0]{index=0}

**Attack types and counts (multi-class):**
- Normal: 300,000
- Backdoor: 20,000
- DDoS: 20,000
- DoS: 20,000
- Injection: 20,000
- Password: 20,000
- Ransomware: 20,000
- Scanning: 20,000
- XSS: 20,000
- MITM: 1,043 :contentReference[oaicite:1]{index=1}

### 2) UNSW-NB15
UNSW-NB15 contains nine attack families and a normal class: **Fuzzers, Analysis, Backdoors, DoS, Exploits, Generic, Reconnaissance, Shellcode, Worms**. :contentReference[oaicite:2]{index=2}  
The official release includes:
- A full set of **2,540,044** records across four CSV files, and
- A standard train/test split: **175,341 (train)** and **82,332 (test)** records. :contentReference[oaicite:3]{index=3}

**Record distribution by category (full dataset):**
- Normal: 2,218,761
- Fuzzers: 24,246
- Analysis: 2,677
- Backdoors: 2,329
- DoS: 16,353
- Exploits: 44,525
- Generic: 215,481
- Reconnaissance: 13,987
- Shellcode: 1,511
- Worms: 174 :contentReference[oaicite:4]{index=4}

---

## Scope and Objective
High-dimensional network/IoT traffic often contains redundant or weakly-informative features that can reduce generalization and increase computational cost. This work evaluates whether a **layered feature optimization strategy** can yield a compact, discriminative subset that improves stability and performance across different deep sequence models.

---

## Methodology

### 1) Data Preprocessing
- Data cleaning and consistency checks
- Feature scaling/normalization
- Label/feature encoding
- Distribution inspection to support fair evaluation

### 2) Feature Optimization (Primary Contribution)
A multi-stage feature selection pipeline is applied to reduce redundancy while preserving discriminative information:

1. **Mutual Information (MI):** ranks features via dependency with labels (captures nonlinear association)
2. **LASSO:** embedded sparse selection via coefficient shrinkage
3. **Feature union:** combines MI- and LASSO-selected subsets to retain complementary signals
4. **RFECV:** wrapper-based elimination with cross-validation to obtain an optimal final subset

This design integrates filter, embedded, and wrapper selection to produce a compact feature set for downstream deep models.

### 3) Hybrid Deep Models Evaluated
Optimized features are evaluated using multiple CNN–RNN–Attention variants:

- CNN + LSTM + Attention
- CNN + BiLSTM + Attention
- CNN + GRU + Attention
- CNN + BiGRU + Attention

CNN layers learn local feature interactions; recurrent layers model sequential dependencies; attention emphasizes salient patterns relevant to intrusion classification.

---

## Evaluation
- Binary classification: Attack vs Normal
- Multi-class classification: attack family/type prediction
- Standard classification metrics are reported for model comparison
- Comparisons are conducted under consistent preprocessing/feature settings to support fairness

---


