# Anomaly-Detection-in-Credit-Card-Transactions-using-K-Means

##  Overview
This project focuses on detecting fraudulent credit card transactions using unsupervised machine learning techniques. Due to the highly imbalanced nature of the dataset, clustering is used to identify unusual patterns without relying on labeled data.

---

##  Objective
- Detect anomalous (fraudulent) transactions using clustering techniques  
- Analyze how well clusters match actual fraud cases  
- Understand hidden transaction patterns  

---

##  Dataset
- Source: Kaggle - Credit Card Fraud Detection Dataset  
- Features: V1–V28 (anonymized), Time, Amount  
- Target: Class (0 = Normal, 1 = Fraud)  
- Dataset is highly imbalanced  

---

##  Tech Stack
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Seaborn  
- Scikit-learn  

---

##  Project Workflow

#### 1. Data Understanding
- Loaded and explored dataset  
- Checked for missing values  
- Analyzed class imbalance  

#### 2. Data Preprocessing
- Scaled features using StandardScaler  
- Prepared data for clustering  

#### 3. Clustering
- Applied K-Means Clustering  
- Grouped transactions into clusters  
- Identified potential anomaly clusters  

#### 4. Evaluation
- Compared clustering output with actual fraud labels  
- Evaluated detection effectiveness  

---

##  Key Insights
- Fraud transactions form distinct clusters due to abnormal patterns  
- Majority of transactions are normal, making detection difficult  
- Clustering helps in identifying hidden anomalies without supervision  

---

##  Results
- Successfully identified suspicious transaction groups  
- Clustering proved useful for anomaly detection  
- Performance depends on proper preprocessing and cluster selection  

---
