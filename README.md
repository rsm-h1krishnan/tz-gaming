# 🎮 TZ Gaming: Optimal Targeting of Mobile Ads



## Executive Summary
**TZ Gaming**, a rapidly growing mobile game developer, utilizes the **Vneta** ad network to acquire new customers. While current ad campaigns break even, the CEO, Matt Huateng, sees an opportunity to leverage data science to optimize ad targeting and increase profitability.

This project compares the efficacy of building an **internal logistic regression model** versus subscribing to **Vneta’s proprietary predictive algorithm**. The goal is to determine the most profitable strategy for future ad campaigns involving **20 million impressions**.

---

## Business Problem & Objectives
The primary challenge is to identify which mobile app users are most likely to click on an ad and convert into paying customers. The company faces a strategic decision between four options:

1.  **Spam All:** Target all prospects randomly.
2.  **Current Approach:** Continue with the status quo (random targeting).
3.  **Internal Analytics:** Buy data ($50k) and use a custom Logistic Regression model.
4.  **Proprietary Service:** Subscribe to Vneta's consulting service ($150k).

### Key Financial Assumptions
* **Cost per Mille (CPM):** $10 (Cost per 1,000 impressions).
* **Conversion Rate:** 5% (Click-to-Signup).
* **Customer Lifetime Value (CLV):** $25.

---

##  Data Overview
The analysis utilizes a dataset of **115,488 observations** (impressions), split into training (75%) and testing (25%) sets.

| Variable | Description |
| :--- | :--- |
| **`click`** | **Target Variable.** Did the user click? (yes/no) |
| `time_fct` | Time of day strata (categorical). |
| `app` | The specific mobile application where the ad was displayed. |
| `mobile_os` | Operating System (iOS, Android, Other). |
| `impua` | Number of past impressions the user has seen (Ad Fatigue metric). |
| `clua` | Number of past clicks the user has made (Engagement metric). |
| `ctrua` | Past Click-Through Rate of the user. |
| `pred_vneta` | Predicted probability of click from Vneta's proprietary algorithm. |

---

## Methodology
1.  **Exploratory Data Analysis (EDA):** Analyzed relationships between features and click probability using correlation matrices and distribution plots.
2.  **Logistic Regression Modeling:**
    * Built a model using the `pyrsm` library to predict `click == "yes"`.
    * Features used: `time_fct`, `app`, `mobile_os`, `impua`, `clua`, `ctrua`.
3.  **Model Evaluation:**
    * Evaluated using **Pseudo R-squared (McFadden)**: 0.109.
    * **Area Under the Curve (AUC)**: 0.792.
    * Analyzed **Permutation Importance** to identify key drivers.
4.  **Profitability Analysis:**
    * Calculated expected profit for all 4 strategic options on the test set.
    * Extrapolated results to a hypothetical 20-million impression campaign.

---

## Key Insights & Findings
* **Platform Matters:** **Android users** showed a significantly higher probability of clicking compared to iOS users.
* **Ad Fatigue is Real:** The variable `impua` (impressions per user) showed a negative correlation with clicks. Users who see the ad too many times are **less likely to engage**, suggesting TZ Gaming should cap impression frequency.
* **Past Behavior Predicts Future Action:** Users with a history of clicking (`clua`, `ctrua`) were the highest value targets for retargeting.
* **Model Performance:** The internal Logistic Regression model provided a robust lift over random targeting, offering a cost-effective alternative to Vneta's expensive consulting service.

---

## Recommendation
Based on the financial analysis, **Option 3 (Internal Analytics)** is recommended.

* It generates significantly higher profit than the "Spam All" approach.
* It avoids the high fixed cost ($150k) of Vneta's proprietary service while delivering comparable predictive accuracy.
* **Actionable Strategy:** Focus ad spend on Android users and implement frequency capping to reduce ad fatigue.

---

## Technologies Used
* **Python:** Core programming language.
* **Pandas & NumPy:** Data manipulation and calculation.
* **Pyrsm:** Marketing analytics library for logistic regression and lift charts.
* **Matplotlib & Seaborn:** Data visualization.
* **Jupyter Notebook:** Interactive coding environment.

---


