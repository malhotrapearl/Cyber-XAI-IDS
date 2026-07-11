# 🛡️ Cyber-XAI-IDS

An Explainable AI-based Network Intrusion Detection System using Machine Learning and SHAP Explainability on the NSL-KDD dataset.

 📌 Overview

Cyber-XAI-IDS is a machine learning-based Network Intrusion Detection System (NIDS) that classifies different types of network attacks and explains the model's predictions using Explainable AI (SHAP).

The project follows a complete end-to-end machine learning pipeline including data preprocessing, model training, evaluation, explainability, and comparison of multiple classifiers.

🚀 Features

- Exploratory Data Analysis (EDA)
- Data Preprocessing
- Multi-Class Attack Classification
- Class Imbalance Handling using SMOTE
- Multiple Machine Learning Models
- XGBoost-based Intrusion Detection
- SHAP Explainability
- Model Performance Comparison

📂 Project Structure

text
Cyber-XAI-IDS
│
├── dataset/
│   ├── KDDTrain+.txt
│   └── KDDTest+.txt
│
├── models/
│
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_Preprocessing.ipynb
│   ├── 03_Model_Training.ipynb
│   ├── 04_SMOTE_Experiment.ipynb
│   ├── 05_Boosting_Models.ipynb
│   ├── 06_SHAP_Explainability.ipynb
│   └── 07_Final_Comparison.ipynb
│
├── requirements.txt
└── README.md


📊 Dataset

**Dataset:** NSL-KDD

Attack Categories:

- Normal
- DoS
- Probe
- R2L
- U2R


 🤖 Machine Learning Models

- Logistic Regression
- Decision Tree
- Random Forest
- Random Forest + SMOTE
- XGBoost
- LightGBM
- CatBoost


 📈 Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | 76.20% |
| Decision Tree | 76.08% |
| Random Forest | 74.73% |
| Random Forest + SMOTE | 74.97% |
| XGBoost | **77.23%** |
| CatBoost | 76.52% |
| LightGBM | 73.68% |

🏆 **Best Model: XGBoost**



🔍 Explainable AI

The project uses SHAP (SHapley Additive Explanations) to explain model predictions.

Generated visualizations include:

- SHAP Summary Plot
- Feature Importance Plot
- SHAP Interaction Plot
- Waterfall Plot

🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- CatBoost
- SHAP
- Jupyter Notebook

▶️ Installation

Clone the repository:

```bash
git clone https://github.com/malhotrapearl/Cyber-XAI-IDS.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebooks sequentially.


📌 Future Improvements

- Hyperparameter Optimization
- Streamlit Dashboard
- Real-Time Intrusion Detection
- Deep Learning Models (LSTM/CNN)

👩‍💻 Author

**Pearl Malhotra**

B.Tech Artificial Intelligence & Data Science

Amrita Vishwa Vidyapeetham