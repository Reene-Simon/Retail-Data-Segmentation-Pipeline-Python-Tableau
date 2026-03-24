# 📊 Customer Retention Strategy: RFM Analytics & Dashboard

**Author:** [Your Name]  
**Tools Used:** Python (Pandas, Datetime), Tableau, Jupyter Notebook  
**Techniques:** Data Wrangling, Cohort Analysis, RFM Segmentation, Quantile Binning (`qcut`)

---

## 📑 Executive Summary
In retail, acquiring a new customer is 5x more expensive than retaining an existing one. This project analyzes a dataset of **1,048,575 historical transactions** to build a behavioral segmentation model (RFM) capable of identifying high-value customers and flagging churn risks before they happen. 

**Key Business Impact:** * Identified a core group of **1,468 "Champions"** driving **£12.1M** (nearly 70%) of total revenue.
* Pinpointed **£1.12M in "At Risk" revenue** from formerly loyal customers requiring immediate re-engagement campaigns.

---

## 🧠 The Business Problem
A massive customer database often masks underlying churn. Treating all customers equally leads to wasted marketing spend. The objective of this project was to:
1. Move beyond simple demographic data and score customers based on actual purchasing behavior.
2. Build an automated engine to categorize customers into distinct actionable segments.
3. Create a visual, interactive dashboard for non-technical stakeholders (Marketing/Sales Managers) to deploy targeted campaigns.

---

## 🛠️ Methodology (The Technical Build)

### 1. Data Cleaning & Preprocessing (Python)
* Handled missing values (removed 25% "Guest Checkout" noise).
* Filtered out negative quantities (returns) and negative prices (bad debt adjustments) to focus on Gross Demand.
* Converted string dates to `datetime` objects for accurate time-series calculations.

### 2. RFM Engine Construction
Calculated the three core metrics for each unique `Customer ID`:
* **Recency (R):** Days since the customer's last purchase relative to a dataset snapshot.
* **Frequency (F):** Total number of unique invoices/visits.
* **Monetary (M):** Total historical spend (Customer Lifetime Value proxy).

### 3. Algorithmic Scoring
Utilized Pandas Quantile Binning (`pd.qcut`) to divide the customer base into relative quintiles (scores 1-5). This ensures the model dynamically adapts to the data distribution rather than relying on arbitrary, hard-coded thresholds. 

---

## 📈 Key Insights & Strategic Recommendations

Based on the Tableau visualization of the generated RFM scores, I developed the following targeted marketing playbook:

| Segment | Customer Count | Financial Impact | Strategic Recommendation |
| :--- | :--- | :--- | :--- |
| **🏆 Champions** | 1,468 | £12.1M | **VIP Lock-in:** Do not discount. Offer early access to new product lines and dedicated account management. |
| **⚠️ At Risk** | 359 | £1.1M | **Urgent Win-Back:** Deploy a 48-hour localized email sequence highlighting items left in their past baskets with a 20% incentive. |
| **🌱 Potential Loyalists** | 480 | £400k+ | **Frequency Ladder:** Use gamification (e.g., "Make 1 more purchase to unlock Gold Tier") to increase their visit rate. |
| **💤 Hibernating** | 1,504 | Low | **Cost-Control:** Exclude from expensive direct mail or high-CAC digital ads. Use low-cost automated newsletters only. |

---

## 📂 Repository Structure
* `Analytics_Project.ipynb`: The core Python code containing all data wrangling, feature engineering, and RFM scoring.
* `rfm_analysis_final.csv`: The clean, exported dataset used for visualization.
* `Customer_Retention_Strategy_Project.pdf`: The final 4-slide strategy presentation.
* **Tableau Dashboard:** [Insert Link to your Tableau Public Dashboard Here]

---
*This project bridges the gap between raw data engineering (BCA) and actionable business strategy (MBA).*
