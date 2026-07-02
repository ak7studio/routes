# Routes: Breaking the Duopoly in India's Food Delivery Sector

Developed as a Capstone Project for the **Professional Certificate Programme in Product Management (PCPPM)** at the **Indian Institute of Management Kozhikode (IIM-K)**[cite: 8, 9].

---

## 📌 Project Executive Summary
The Indian online food delivery market is on a hyper-growth trajectory, projected to scale from **USD 72.12 Billion in 2024** to **USD 352.72 Billion by 2034** ($CAGR > 17\%$)[cite: 8, 9]. However, market value is aggressively concentrated under an entrenched **95% duopoly** (Zomato commanding 55–58% and Swiggy commanding 42–45% as of 2025)[cite: 8]. This lack of alternative options subjects restaurant partners to stifling commission structures (up to 30% per order) and leaves critical customer needs around health-centric custom metrics, transparency, and personalization underserved[cite: 8, 9].

**"Routes"** is a disruptive third platform engineered to realign this value asymmetry[cite: 8, 9]. It addresses a core product management problem:  
> *“How can a next-generation platform optimize product features and customer experience to maximize retention, growth, and partner loyalty in a competitive duopoly environment?”*[cite: 9]

This repository contains the rigorous empirical datasets, digital experimentation logs, statistical validations, and agile frameworks used to design, calibrate, and build the data-driven product strategy for Routes.

---

## 📂 Core Datasets & Analytics Framework
The strategic foundations of Routes are backed by 4 primary data assets:

### 1. Conjoint Behavioral Modeling (`Routes_conjoint_analysis.xlsx`)
To deconstruct consumer choice and understand exactly what drives platform switching, a full-profile conjoint analysis simulation was run across multi-attribute level combinations[cite: 9, 11]. 
* **Key Finding:** **Delivery Time** emerged as the absolute highest priority factor influencing customer utility, scoring **2.17 in overall attribute importance**. It significantly outperformed **Menu Variety (1.41)** and **Discounts/Rewards (1.29)**[cite: 4, 9, 11].
* **Actionable Insight:** Before Routes can win on business metrics (fair commissions, organic farm partnerships), it *must* meet or outperform the incumbents' logistics infrastructure baseline[cite: 9, 10]. Speed is a non-negotiable prerequisite to entry[cite: 4, 9].

### 2. Market Basket Transaction Optimization (`Routes_basket_data.csv`)
An association rule mining dataset analyzing **1,000 discrete multi-item user baskets** across 27 trending food items was evaluated via the **Apriori Algorithm** to maximize core transactional parameters[cite: 11].
* **Key Finding:** A highly significant, bidirectional correlation was unlocked between **Chocolate Cake** and **Ice Cream**, surfacing a **Support level of 12.1%** and a **Lift score of 3.87** (meaning these products are purchased together nearly 4 times more often than random chance)[cite: 11].
* **Actionable Insight:** The platform recommendation engine bypasses standard intuition and deploys structured cross-category **"Sweet Treat Bundles"** directly at checkout[cite: 11]. This data-driven recommendation loop boosts the core platform **Average Order Value (AOV) from a ₹350 baseline to a projected target of ₹420** (+20% lift)[cite: 4, 11].

### 3. Quantitative Primary Research (`Routes_survey_data_repsondents.csv`)
Raw survey responses from 85 active multi-city consumer respondents were mapped across precise mathematical categories to evaluate customer friction thresholds[cite: 9, 11].
* **Statistical Validation (Correlation):** A strong negative correlation (**$r = -0.86$**) was proven between actual **Order Delivery Time** and **Food Temperature Satisfaction**[cite: 4, 11].
* **Statistical Validation (Regression):** Linear regression testing verified that **Food Freshness** serves as a vital predictive anchor for overall customer taste impressions, yielding an **$R^2 = 0.74$ ($p < 0.001$)**[cite: 9].

### 4. Advanced Dimensional Reduction & Segmentation (`Routes_survey_DescriptiveAnalysis.xlsx`)
To translate raw survey insights into highly specialized cohorts, **Factor Analysis** and **K-Means Cluster Segmentation ($k=3$)** were applied to the primary responses[cite: 9, 11]:
* **Cluster 0 — Service Sensitive Cohort:** Yields average metric responses but is highly sensitive to customer service attentiveness[cite: 11].
* **Cluster 1 — Value-Conscious Adopters:** Demonstrates the highest base satisfaction scores but is highly reactive to price, menu thresholds, and volumetric sizing[cite: 11].
* **Cluster 2 — Experience Driven Cohort:** Low base platform satisfaction, but highly influenced by contextual ambiance, interface premium aesthetics, and customization[cite: 11].
* **Statistical Significance:** An **ANOVA (Analysis of Variance)** verification confirmed deep segment boundaries with a calculated **F-Value of 23.43 ($p < 0.001$)**[cite: 11].

---

## 🛠️ Hybrid Product Lifecycle Framework
Routes replaces traditional linear development cycles by linking three core frameworks into an integrated execution layer:

```text
  [ DESIGN THINKING ] ➔➔➔➔➔➔ [ LEAN STARTUP ] ➔➔➔➔➔➔ [ AGILE / SCRUM ]
Uncovers Unarticulated Needs    Tests Hypotheses via MVP    Sprints & Production Feature Delivery
