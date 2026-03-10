%%writefile README.md
# 🏦 Loan Risk Predictor

A machine learning web app that predicts loan default risk
using real-world credit bureau data.

## 📊 Project Overview
- Dataset: 1.7 million real loan records
- Goal: Predict which borrowers are likely to default
- Best Model: Tuned XGBoost (98% recall)

## 🛠️ Tech Stack
- Python
- XGBoost
- Scikit-learn
- Streamlit
- Plotly
- Pandas

## 📈 Model Performance
| Model | Recall | Accuracy |
|-------|--------|----------|
| Logistic Regression | 96% | 64% |
| Random Forest + SMOTE | 29% | 96% |
| XGBoost | 73% | 79% |
| Tuned XGBoost | 98% | 63% |

## 🔍 Key Findings
- 1.26% of borrowers are high risk
- Top risk factors: loan status, outstanding debt, total credit
- Class imbalance handled with scale_pos_weight
- Hyperparameter tuning improved recall by 25%

## 🚀 How To Run
```bash
pip install -r requirements.txt
streamlit run app.py
```

## 📁 Project Structure
```
loan-risk-predictor/
├── app.py              # Streamlit web app
├── requirements.txt    # Dependencies
├── README.md          # Project documentation
├── tuned_model.pkl    # Best trained model
└── features_model.pkl # Feature engineered model
```

## 👤 Author
Built as a complete beginner data science project
using real Kaggle credit bureau data
```

print("README created!")
```

---

## 🚀 Step 5 — Upload To GitHub
```python
%%writefile upload_to_github.sh
git config --global user.email "YOUR_EMAIL"
git config --global user.name "YOUR_NAME"

git init
git add app.py requirements.txt README.md tuned_model.pkl features_model.pkl feature_names.pkl
git commit -m "Initial commit - Loan Risk Predictor"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/loan-risk-predictor.git
git push -u origin main
```

---

## ⚠️ Before Running Step 5

Replace these 3 things:
| Placeholder | Replace With |
|------------|-------------|
| `YOUR_EMAIL` | Your GitHub email |
| `YOUR_NAME` | Your GitHub username |
| `YOUR_USERNAME` | Your GitHub username |

Then run:
```python
!bash upload_to_github.sh
```

---

## ✍️ Write This In Your Text Cell
