# SEVAMITR — Predictive Financial Stability for Irregular-Income Workers

**Predict. Protect. Prepare.**

SEVAMITR is an intelligent, machine learning-powered financial stability system designed to help gig workers, cab drivers, freelancers, and individuals with irregular incomes manage their finances, anticipate financial risks, and build sustainable financial resilience.

Unlike traditional budgeting applications that focus primarily on tracking past expenses, KAVACH adopts a proactive approach by predicting future financial instability, generating personalised savings recommendations, and identifying alternative earning opportunities during periods of income disruption.

## Key Features

### Predictive Financial Intelligence
- Predicts daily essential expenses, upcoming bills, monthly expenditure, and future income using machine learning.
- Generates personalised savings recommendations based on daily earnings and financial obligations.
- Dynamically adjusts financial recommendations using historical income patterns.

### Seasonal Risk Detection
- Identifies financially challenging periods known as **lean months**.
- Combines seasonal research, predicted earnings, and personal financial history to assess financial risk.
- Encourages users to build emergency reserves before anticipated income shortages.

### Intelligent Savings Management
- Calculates daily savings requirements based on remaining monthly expenses.
- Separates current-month savings from future lean-month reserves.
- Tracks emergency fund contributions, withdrawals, and financial protection progress.
- Adapts savings recommendations according to available income.

### SkillBridge — Alternative Income Opportunities
- Automatically activates when the user's daily earnings are zero.
- Recommends alternative jobs based on selected skills and preferred travel distance.
- Utilises NLP, TF-IDF, cosine similarity, and Random Forest to rank suitable job opportunities.
- Considers expected earnings, travel expenses, and skill compatibility.

### Adaptive Financial Personalisation
- Maintains persistent financial records using SQLite.
- Incorporates historical earnings and savings behaviour into future recommendations.
- Reduces dependence on synthetic reference data as personal financial history becomes available.

### Interactive Data Visualisation
- Seasonal financial risk analysis.
- Predicted income versus expenditure.
- Daily income allocation.
- Emergency reserve projections.
- Historical financial performance.
- Machine learning model comparison and feature importance.

## Technology Stack

| Component | Technology |
|---|---|
| Programming Language | Python |
| Financial Prediction | Gradient Boosting Regressor |
| Job Recommendation | Random Forest Regressor |
| Natural Language Processing | TF-IDF, Cosine Similarity |
| Machine Learning | Scikit-learn |
| Data Processing | Pandas, NumPy |
| Database | SQLite |
| Data Visualisation | Plotly, Matplotlib |
| Model Serialization | Pickle |
| Development Environment | Google Colab |

## System Workflow

1. Collect the user's monthly expenditure and daily earnings.
2. Analyse historical financial behaviour and seasonal income patterns.
3. Predict expenses, future income, and financial risks.
4. Generate personalised savings and emergency reserve recommendations.
5. Identify upcoming lean months and prepare financial protection strategies.
6. Activate SkillBridge when daily earnings are zero.
7. Store financial records to improve future personalisation.

## Our Vision

SEVAMITR aims to transform financial management for irregular-income workers from a reactive process into a predictive, preventive, and adaptive system.

By combining financial intelligence with alternative employment recommendations, SEVAMITR empowers workers to prepare for financial uncertainty rather than simply react to it.

## Dataset and Project Status

KAVACH is currently a proof-of-concept developed using synthetic financial and employment datasets. Real-world deployment would require further validation using actual financial records and live employment opportunities.

## Developed By

**Team:** Stark Industry Interns  
**Team ID:** 32  
**Competition:** Code Rush  
**Institution:** CMR Institute of Technology (CMRIT)

---

**SEVAMITR — Because irregular income shouldn't mean an unstable future.**
