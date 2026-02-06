📉 Customer Churn Prediction System

An end-to-end Machine Learning + Analytics platform that predicts customer churn probability, analyzes retention risk, and provides business insights through an interactive dashboard.

Designed to showcase Data Analyst • Data Scientist • ML Engineer • AI Engineer skills in a production-ready architecture.

🚀 Project Highlights

This system enables businesses to:

📊 Predict customer churn probability

🔎 Identify high-risk customers

📈 Monitor churn trends over time

🧠 Analyze behavioral & demographic drivers

🎯 Support data-driven retention strategies

🖥️ Visualize insights in an interactive dashboard

🏗️ System Architecture
Pipeline Flow
Dataset → Data Cleaning → Feature Engineering → ML Training → Saved Model
        → Streamlit Dashboard → Prediction Engine → SQLite Logs

📂 Project Structure
customer-churn-analytics/
│
├── app/
│   └── app.py                  # Streamlit dashboard
│
├── data/
│   └── churn_dataset.csv       # Training dataset
│
├── models/
│   ├── churn_model.pkl         # Trained ML model
│   └── feature_columns.pkl     # Feature schema
│
├── database/
│   └── churn.db                # Prediction logs
│
├── src/
│   ├── train_model.py          # Model training pipeline
│   └── preprocess.py           # Data preprocessing
│
├── requirements.txt
├── README.md
└── .gitignore

🧠 Machine Learning Details
Model Pipeline

Missing value handling

Feature encoding (OneHotEncoder)

Feature scaling (StandardScaler)

Classification model:

Logistic Regression / Random Forest / XGBoost (configurable)

Evaluation Metrics

Accuracy

Precision / Recall

F1-Score

ROC-AUC

🖥️ Dashboard Features

📊 KPI summary cards

📈 Churn trend visualization

🔔 High-risk customer alerts

👥 Customer profile analysis

🎯 Real-time churn prediction form

🗂️ Prediction history logging

⚙️ Installation & Run
1️⃣ Clone the repository
git clone https://github.com/Jay1212Hack/customer-churn-prediction.git
cd customer-churn-prediction

2️⃣ Create virtual environment
python -m venv venv
venv\Scripts\activate     # Windows

3️⃣ Install dependencies
pip install -r requirements.txt

4️⃣ Train the model
python src/train_model.py

5️⃣ Run the dashboard
streamlit run app/app.py

📊 Use Cases

Telecom churn reduction

Subscription retention analytics

Banking customer attrition monitoring

SaaS user engagement analysis

🧩 Tech Stack

Python

Pandas, NumPy, Scikit-learn

Streamlit

SQLite

Plotly / Matplotlib

👨‍💻 Author

Jay Selvam S
📧 jayaselvam411@gmail.com

🔗 GitHub: https://github.com/Jay1212Hack
