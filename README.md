# alrIEEEna'26 – IEEE ML Challenge  
## Team: Zero Bias

------------------------------------------------------------

## 📌 Problem Statement

The objective of this challenge is to build a binary classification model to detect device fault conditions using 47 numerical sensor-based features (F01–F47).

Target Variable:
- 0 → Normal Condition
- 1 → Fault Condition

Evaluation Metrics:
- F1-score
- Accuracy

------------------------------------------------------------

## 📊 Dataset Overview

- Training Samples: 43,776  
- Features: 47 numerical features (F01–F47)  
- No missing values  
- Moderately balanced classes (~60% Normal, ~40% Faulty)  

The dataset represents quantitative operational measurements captured from an embedded monitoring system. The task is to classify whether a device is operating normally or experiencing a fault.

------------------------------------------------------------

## 🔎 Approach

1️⃣ Data Analysis  
- Verified absence of missing values.  
- Checked class distribution.  
- Confirmed no data leakage.  
- Observed strong separability between classes.  

2️⃣ Model Selection  

We selected XGBoost Classifier due to:
- Strong performance on structured tabular data  
- Ability to model nonlinear feature interactions  
- Built-in regularization  
- Robust performance without feature scaling  

3️⃣ Cross-Validation Strategy  

- Used Stratified 5-Fold Cross-Validation  
- Generated Out-of-Fold (OOF) predictions  
- Evaluated performance using ROC-AUC, F1-score, and Accuracy  
- Verified model stability  

4️⃣ Final Model Configuration  

XGBClassifier(
    n_estimators=800,
    learning_rate=0.03,
    max_depth=6,
    subsample=0.8,
    colsample_bytree=0.8,
    random_state=42,
    eval_metric="logloss"
)

5️⃣ Threshold Optimization  

Since evaluation metrics include F1-score and Accuracy, we optimized the classification threshold using OOF predictions.

Optimal Threshold: 0.42

Cross-Validation Results:
- ROC-AUC ≈ 0.9985  
- F1-score ≈ 0.9803  
- Accuracy ≈ 0.9845  

Threshold tuning significantly improved performance compared to the default 0.5 threshold.

------------------------------------------------------------

## 🏁 Final Pipeline

1. Load training and test datasets  
2. Perform Stratified Cross-Validation  
3. Tune hyperparameters in a controlled manner  
4. Optimize threshold for F1-score  
5. Train final model on full training dataset  
6. Generate predictions for test set  
7. Export FINAL.csv  

------------------------------------------------------------

## 📂 Repository Structure

ZeroBias_alrIEEEna26/
│
├── data/
│   ├── TRAIN.csv
│   ├── TEST.csv
│
├── ZeroBias_alrIEEEna26_Final.ipynb
├── FINAL.csv
├── requirements.txt
└── README.md

------------------------------------------------------------

## ▶️ How to Run

1. Install dependencies:
   pip install -r requirements.txt

2. Open and execute:
   ZeroBias_alrIEEEna26_Final.ipynb

3. The submission file FINAL.csv will be generated automatically.

------------------------------------------------------------

## 🧠 Key Insights

- The dataset exhibits strong class separability  
- Proper cross-validation prevented overfitting  
- Controlled hyperparameter tuning improved robustness  
- Threshold optimization significantly improved F1-score  
- Structured ML pipeline ensured reliable generalization  

------------------------------------------------------------

## 🚀 Conclusion

The final model demonstrates strong classification performance under robust cross-validation. The solution emphasizes structured experimentation, validation rigor, and metric-aligned optimization.

Team: Zero Bias