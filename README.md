# Application of Machine Learning Models for the Development of Network-Based Intrusion Detection Systems

## Overview

In today's cybersecurity landscape, **Intrusion Detection Systems (IDS)** play a crucial role in protecting network infrastructures. According to recent statistics, companies such as Amazon faced between **100 to 750 million network attacks per day in 2024** [1]. Early IDS solutions were **host-based**, monitoring only local server interfaces [2], but with the evolution of networked environments, **network-based IDS** have become essential for real-time traffic monitoring and attack detection.

This project applies **machine learning techniques** on the **NSL-KDD dataset** to evaluate the performance of several classification algorithms for intrusion detection, including:

- Naive Bayes Classifier  
- Decision Tree Classifier  
- Random Forest Classifier  
- Multi-Layer Perceptron (MLP)

---

## Dataset: NSL-KDD

The **NSL-KDD dataset** is a refined version of the well-known **KDD’99** dataset, designed to address issues of imbalance and redundancy. It was introduced by **Tavallaee et al. (2009)** [4] to provide a more reliable foundation for evaluating IDS algorithms.

### Dataset Characteristics
- Derived from DARPA’s raw TCP/IP data captures.  
- Includes **24 types of attacks in training data** and **14 new types** in test data.  
- Corrected for imbalance and duplicate records.  

Each record is labeled as either **normal** or belonging to one of four major **attack categories**:
1. **Denial of Service (DoS)** – flooding-based attacks that disable services.  
2. **Remote to Local (R2L)** – unauthorized remote access to a local system.  
3. **User to Root (U2R)** – privilege escalation attacks.  
4. **Probing** – scanning and reconnaissance activities.

### Class Distribution
Training set:
- Normal: 67,343  
- DoS: 45,927  
- Probe: 11,656  
- R2L: 995  
- U2R: 52  

Testing set:
- Normal: 9,711  
- DoS: 7,460  
- Probe: 2,421  
- R2L: 2,885  
- U2R: 67  

Due to strong class imbalance (especially in R2L and U2R), the dataset was **converted to a binary classification problem** for this project:
- **Normal** – normal network traffic  
- **Abnormal** – all attack types combined  

---

## Data Processing and Feature Selection

Machine learning algorithms require well-prepared, numerical data. The following preprocessing steps were applied:

### 1. Feature Scaling
Features like `duration`, `src_bytes`, and `dst_bytes` have wide value ranges. **Standard scaling** ensures uniform influence across all features and accelerates convergence in gradient-based models such as MLP.

### 2. Categorical Encoding
Categorical variables were transformed using **One-Hot Encoding**, converting each category into a binary feature to avoid implying ordinal relationships.

### 3. Feature Selection
Two main feature selection strategies were used:
- **F-statistical method** — selects top `k` features based on statistical significance.
- **Feature importance from Random Forest** — measures how much each feature contributes to decision-making.  
A **union** of both methods was also evaluated for combined robustness.

### 4. Evaluation Metrics
Models were evaluated using:
- **Accuracy**
- **Precision**
- **Recall**
- **False Positive Rate (FPR)**

### 5. Hyperparameter Optimization
Performed using **scikit-learn’s**:
- `RandomizedSearchCV` – random subset search for efficiency.
- `GridSearchCV` – exhaustive parameter search for optimal fine-tuning.

---

## Results

### Naive Bayes Classifier
- **Best accuracy:** 67.4% (F-statistics)
- **High recall (~0.93)** but **very high FPR (~0.52)**
- Poor generalization on feature unions or importance-based selections.
- Unstable model, prone to misclassifying normal traffic as attacks.

| Feature Selection | Accuracy | Precision | Recall | FPR |
|-------------------|-----------|------------|--------|-----|
| None | 0.306 | 0.068 | 0.048 | 0.499 |
| F-statistics | 0.674 | 0.575 | 0.926 | 0.517 |
| Union | 0.524 | 0.032 | 0.004 | 0.082 |
| Feature Importance | 0.524 | 0.032 | 0.004 | 0.082 |

---

### Decision Tree Classifier
- **Best configuration:** union of F-statistics and feature importance  
- **Accuracy:** 79.5%, **Recall:** 0.91, **FPR:** 0.30  
- Provided the best balance between detection rate and false positives.

| Feature Selection | Accuracy | Precision | Recall | FPR |
|-------------------|-----------|------------|--------|-----|
| None | 0.484 | 0.254 | 0.102 | 0.227 |
| F-statistics | 0.601 | 0.525 | 0.764 | 0.522 |
| Union | **0.795** | **0.701** | **0.915** | **0.295** |
| Feature Importance | 0.499 | 0.460 | 0.931 | 0.828 |

---

### Random Forest Classifier
- Outperformed Naive Bayes and Decision Tree in nearly all configurations.  
- **Best balance:** union-based feature selection  
- **Accuracy:** 75.8%, **Recall:** 0.93, **FPR:** 0.37  

| Feature Selection | Accuracy | Precision | Recall | FPR |
|-------------------|-----------|------------|--------|-----|
| None | 0.763 | 0.649 | 0.975 | 0.398 |
| F-statistics | 0.735 | 0.668 | 0.764 | 0.287 |
| Union | **0.758** | **0.655** | **0.926** | **0.369** |
| Feature Importance | 0.714 | 0.611 | 0.928 | 0.448 |

---

### Multi-Layer Perceptron (MLP)
- Performance highly dependent on feature selection.  
- Best results with **F-statistics**, but still limited due to high false positives.  
- Indicates that this feature preprocessing is suboptimal for MLP training.

| Feature Selection | Accuracy | Precision | Recall | FPR |
|-------------------|-----------|------------|--------|-----|
| None | 0.570 | 0.808 | 0.002 | 0.0004 |
| F-statistics | 0.672 | 0.575 | 0.908 | 0.507 |
| Union | 0.570 | 0.502 | 0.109 | 0.082 |
| Feature Importance | 0.556 | 0.381 | 0.048 | 0.059 |

---

## Conclusion

This project compared four machine learning models under different feature selection strategies for detecting network intrusions using the **NSL-KDD** dataset.

- **Naive Bayes** – highly unstable with excessive false positives.  
- **Decision Trees** – balanced results, strong recall and accuracy (~80%).  
- **Random Forest** – consistently robust, high detection rates, best overall performance.  
- **MLP** – highly sensitive to feature preprocessing; only effective with F-statistics.

Overall, **Random Forest with combined feature selection (F-statistics + importance)** provided the most practical solution for **network intrusion detection**—balancing **security (attack detection)** and **usability (low false alarms)**.

---

## References

1. Mickle, T. (2024, July 19). *The AI Effect: Amazon Sees Nearly 1 Billion Cyber Threats a Day.* The Wall Street Journal.  
2. Yeung, D. Y., & Ding, Y. X. (2003). *Host-based intrusion detection using dynamic and static behavioral models.* Pattern Recognition, 36(1), 229–243.  
3. Özgür, A., & Erdem, H. (2016). *A review of KDD99 dataset usage in intrusion detection and machine learning between 2010 and 2015.* PeerJ Preprints, 4:e1954v1.  
4. Tavallaee, M., Bagheri, E., Lu, W., & Ghorbani, A. A. (2009). *A detailed analysis of the KDD Cup 99 data set.* In *CISDA 2009: Computational Intelligence for Security and Defense Applications* (pp. 53–58). IEEE Press.

