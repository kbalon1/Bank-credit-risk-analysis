# Bank Credit Risk & Customer Insights Analysis (Berka Dataset)

Comprehensive end-to-end Data Science & Business Intelligence project focusing on predictive credit scoring, financial behavior analysis, and risk management. The project is based on the famous **Berka Dataset** (Czech banking data) and consists of a dual-layered approach: interactive business dashboards built in **Power BI** and a machine learning pipeline developed in **Python (Jupyter Notebook)**.

## 🚀 Project Overview

The primary objective of this project is to mitigate credit losses for a financial institution by identifying high-risk defaults while protecting its primary revenue stream (minimizing loan rejections for creditworthy clients). 

The repository delivers:
1. **Interactive Power BI Dashboard:** Multi-page business intelligence tool covering customer demographics, financial transaction flows, loan health assessment, and strategic KPI monitoring.
2. **Machine Learning Pipeline:** Comparative analysis of four classification algorithms optimized to handle extreme class imbalance and detect potential defaulting customers (`status_new`).

---

## 📊 Phase 1: Interactive Business Dashboards (Power BI)

The Power BI report consists of 4 interactive pages designed for comprehensive monitoring of the bank's operational and credit data:

* **Page 1: Loan Portfolio & Credit Risk** – A dedicated risk-monitoring view that isolates performing loans from problematic ones. It calculates the total financial volume currently at risk and tracks loan duration distributions.
* **Page 2: District & Regional Overview** – Presents the geographical distribution of bank accounts and clients across different Czech districts. It allows tracking metrics like sum of loan and unemployment rates across regions to understand market penetration.
* **Page 3: Client Demographics** – Analyzes the structure of the customer base, including account creation trends, client distribution by age and gender (using a population pyramid), and basic portfolio segmentation.
* **Page 4: Financial Transactions & Cash Flow** – Monitors daily liquidity and cash flows by breaking down total inflows (Credits) and outflows (Debits/Withdrawals). It includes tracking the average account balances and transaction frequencies.

---

## 🤖 Phase 2: Predictive Modeling & Machine Learning (Python)

The Machine Learning workflow addresses a classic banking challenge: **severe class imbalance** (where defaulting clients constitute a small minority of the overall portfolio). Standard classification accuracy was discarded in favor of **Precision, Recall, and F1-Score for the minority class (Class 1)**.

### Exploratory Data Analysis (EDA) Highlights:
* **Multicollinearity Discovery:** Strong correlations ($>0.80$) were identified among balance metrics (`max_balance`, `avg_balance`, `avg_trans_amount`). Tree-based algorithms were selected due to their natural resilience to collinear predictors.
* **Risk Predictor Isolation:** EDA successfully established that `min_balance` (negative correlation of $-0.26$) and the size of monthly `payments` (positive correlation of $0.18$) are the strongest linear signals for financial distress.

### Model Performance Comparison:

| Model | Precision (Class 1) | Recall (Class 1) | F1-Score (Class 1) | Overall Accuracy |
| :--- | :---: | :---: | :---: | :---: |
| **XGBoost** | **0.73** | **0.53** | **0.62** | **93%** |
| **Random Forest** | 0.70 | 0.47 | 0.56 | 92% |
| **Decision Tree** | 0.42 | 0.67 | 0.51 | 86% |
| **Logistic Regression** | 1.00 | 0.27 | 0.42 | 92% |

### Key Findings & Model Interpretation:
* **The Winner - XGBoost:** Emerged as the optimal production model ($F1 = 0.62$). By sequentially learning from previous tree errors and weighting instances, it minimized costly false alarms (73% Precision) while successfully capturing more than half of active defaults.
* **Decision Tree (with Balanced Weights):** Maximized raw risk capture ($Recall = 0.67$), but suffered from excessive false positives ($Precision = 0.42$), which commercially translates to turning away profitable customers.
* **Feature Importance:** Feature importance extraction and **Partial Dependence Plots (PDP)** proved that *behavioral attributes heavily outweigh demographic properties*. The absolute top drivers of credit default are a customer's liquidity floor (`min_balance`) and cash-flow predictability (number of standard operations / standing orders).

---

## 📈 Commercial & Practical Applications

The deployed system can be directly integrated into commercial banking operations across four foundational vectors:

1. **Automated Credit Scoring:** Real-time API endpoints can instantly approve low-risk clients via mobile banking apps, seamlessly routing high-risk profiles to manual underwriting.
2. **Early Warning System (EWS):** Continuous automated scanning of transaction streams flags accounts whose behaviors drift toward the critical thresholds identified by the PDP plots (e.g., dipping below specific liquidity floors), enabling proactive debt restructuring.
3. **Risk-Based Pricing:** Dynamically scales loan interest rates or insurance requirements based on individual probability scores provided by the XGBoost classifier.
4. **Capital Requirement Optimization:** High predictive precision limits credit asset depreciation, reducing the regulatory emergency capital buffer the bank is required to freeze, thereby unlocking liquidity for profitable lending.

---

## 🛠️ Tech Stack & Libraries

* **Business Intelligence:** Microsoft Power BI Desktop (DAX, Power Query)
* **Language & Environment:** Python | Jupyter Notebook
* **Data Science Infrastructure:** NumPy, Pandas
* **Data Visualization:** Matplotlib, Seaborn
* **Machine Learning Frameworks:** Scikit-Learn (Logistic Regression, Decision Trees, Random Forest), XGBoost

---

## 📂 Repository Structure

```text
├── data/                  # Raw financial records from the Berka Dataset
│   ├── account.csv
│   ├── client.csv
│   ├── disp.csv
│   ├── loan.csv
│   └── trans.csv
├── Project.ipynb          # Full Jupyter Notebook containing EDA, Feature Engineering & ML Models
├── Projekt.pbix           # Power BI Dashboard File containing data model and interactive layouts
└── README.md              # Documentation and Project Synthesis