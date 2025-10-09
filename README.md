# Credit Card Default Prediction & Analysis

This project explores and analyzes the **Default of Credit Card Clients Dataset** from the  https://www.kaggle.com/datasets/uciml/default-of-credit-card-clients-dataset.  
It aims to identify patterns that distinguish customers likely to **default** on their credit payments.

---

## 📊 Dataset Overview

- **Source:** [UCI Repository](https://archive.ics.uci.edu/dataset/350/default+of+credit+card+clients)
- **Observations:** 30,000 clients  
- **Features:** 24 attributes + 1 target variable (`default.payment.next.month`)

### Key Columns:
| Column | Description |
|--------|-------------|
| `LIMIT_BAL` | Amount of given credit (NT dollars) |
| `SEX` | Gender (1 = Male, 2 = Female) |
| `EDUCATION` | Education level |
| `MARRIAGE` | Marital status |
| `AGE` | Age of client |
| `PAY_0` to `PAY_6` | History of past payment (April–September) |
| `BILL_AMT1` to `BILL_AMT6` | Bill statements (NT dollars) |
| `PAY_AMT1` to `PAY_AMT6` | Amount paid in previous months |
| `default.payment.next.month` | Default status (1 = Default, 0 = No Default) |

---

## 🧠 Project Goals
1. Understand relationships between demographics, payment history, and defaults.  
2. Visualize key trends (default rate, correlations, payment behaviors).  
3. Prepare data for potential predictive modeling.

---

## 🧩 Analysis Steps
1. **Data Cleaning & Exploration**
   - Converted categorical columns (SEX, EDUCATION, MARRIAGE) to readable labels.
   - Checked for missing values and data types.
2. **Exploratory Data Analysis (EDA)**
   - Visualized default distribution.
   - Examined payment and billing patterns.
   - Computed correlations and visualized with a heatmap.
3. **Insights**
   - ~22% of clients defaulted.
   - Strong correlation between `PAY_0` (most recent payment delay) and default.
   - High credit limits correlate slightly with lower default risk.
   - Most customers have credit limits **below 300,000**.
   - The median credit limit is **around 150,000–200,000**.
   - There are **many high-value outliers**, with a few customers having limits up to **1,000,000**.

---

## 📈 Visualizations
- Count plots for default vs. no-default clients.
  <img width="562" height="552" alt="image" src="https://github.com/user-attachments/assets/ae7ab194-1279-432a-8286-5b7af24df350" />

- Hist plot to see the distribution of card holders age
<img width="584" height="455" alt="image" src="https://github.com/user-attachments/assets/1889783f-fbeb-4775-bca6-9926b5068190" />

- Box plot to show the distribution of credit limits between all customers .
  <img width="588" height="432" alt="image" src="https://github.com/user-attachments/assets/c14ea6a8-c77f-4221-8d3c-881afee614ad" />


- Heatmap showing correlations between features and target.
- <img width="1233" height="1024" alt="image" src="https://github.com/user-attachments/assets/4a4a808b-cb8d-4bb2-a5c9-e49300eff5bc" />


---

## 🛠️ Technologies Used
- **Python**
- **Pandas**, **NumPy**
- **Matplotlib**, **Seaborn**
- **Jupyter Notebook**


