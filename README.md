# Olist E-Commerce BI Dashboard – Full-Funnel Performance & Seller Risk Analysis

**Goal:** Build an integrated BI solution to diagnose why new sellers fail on the platform, uncover the root cause of low ratings, and forecast churn risk—moving beyond a simple "scoreboard" to a diagnostic and predictive decision-support tool.

## Problem Statement
Olist's consolidated reports showed a healthy average review score (3.96), masking a severe underlying issue. While 95.29% of revenue comes from established "Legacy" sellers, only 3% of Marketing Qualified Leads (MQLs) successfully activate. New sellers face a brutal "reputation cliff"—if their average rating drops below 3.5 stars, their orders collapse. This dashboard identifies why this happens and provides actionable recommendations.

## Data Model & Integration (Star Schema)
Five datasets were integrated to create a unified view of the seller journey from marketing lead to post-purchase review.

| Dataset | Role |
| :--- | :--- |
| Marketing Leads | Top-of-funnel (MQLs, origins) |
| Closed Deals | Bridge between marketing and sales |
| Orders | Shipping details & timestamps |
| Order Items | Transactional products, prices, freight |
| Order Reviews | Post-purchase feedback (scores & text) |

**Advanced Modeling Technique:** 
To resolve the **Many-to-Many** relationship caused by multiple items per `order_id` (which caused double-counting of revenue), I created a **`Unique_Orders` Bridge Table**. This transforms the complex M:M relationship into three manageable 1:Many relationships, ensuring a single review score correctly filters all items in that transaction without inflating metrics.

## Dashboard Features (Screenshots)

<img width="634" height="338" alt="Screenshot consolidated report" src="https://github.com/user-attachments/assets/f4d741e3-b0d9-4f96-8e14-1acee9c7bf92" />
<img width="634" height="338" alt="Screenshot ad-hoc report" src="https://github.com/user-attachments/assets/d9c7c397-9cd5-48ed-9ec6-abcc24b8f373" />
<img width="632" height="338" alt="Screenshot diagnostic predictive" src="https://github.com/user-attachments/assets/d144062e-74a0-4402-b5f2-610cf8fd3e14" />

### 1. Executive Overview & The "Leaky" Funnel
- Visualizes the full seller journey. 
- Reveals that while the top-of-funnel has 6,173 MQLs, the activation rate is critically low (3%), highlighting extreme external sensitivity (exacerbated by the May 2018 Trucker Strike).

### 2. Revenue Dependency & Origin Analysis
- **95.29%** (R$5.25M) of total revenue comes from **Legacy Sellers**, while New Sellers contribute just **4.71%** (R$0.26M).
- This extreme dependency proves the current marketing strategy is failing to translate into scalable growth.

### 3. The "3.5-Star Performance Cliff" (Ad-Hoc Scatter Plot)
- **Critical Insight:** Sales do not gradually decline with lower scores. There is a hard "cliff" at **3.5 stars**.
- New sellers are clustered in a "fragile zone." A single 1-star review (often caused by logistics delays) instantly drops their average below 3.5, triggering a month-long sales drought.

### 4. Review Score Polarization
- Customer feedback is highly polarized. Satisfied customers give 5-stars; dissatisfied customers jump straight to 1-star (bypassing 2s and 3s).
- This explains why logistics issues are disproportionately fatal for low-volume new sellers.

### 5. Diagnostic: Logistics as the Root Cause
- **Direct Correlation:** Median delivery time for 1-star sellers is **18 days**, more than double the 8 days for 5-star sellers.
- The platform average of **12.44 days** acts as a "tipping point." Shipping delays during the Trucker Strike permanently damaged seller reputations.

### 6. Predictive Outlook & Churn Warning
- Predictive analysis forecasts a continued decline in active new sellers into June 2018.
- The model warns that without policy intervention (e.g., shielding new sellers from logistics shocks), the platform faces a "reputational bankruptcy" cycle where new talent churns before they can scale.

## Key Business Insights
- **Marketing Leak:** The high drop-off from MQL to Active Seller is not just internal friction, but extreme sensitivity to national logistics crises.
- **Reputation Barrier:** New sellers require a near-perfect score (>3.5) to compete, while legacy sellers can survive with mediocre ratings due to historical trust.
- **The Logistics Tax:** Customers rate the *platform's* delivery experience, but the *seller* permanently bears the 1-star rating. 
- **Urgent Recommendation:** Implement automated "service recovery" (vouchers/apologies) the moment a delivery exceeds the 3-day late threshold to intercept negative reviews before they hit seller records.

## Tech Stack & Tools
- **Visualization & ETL:** Power BI (Power Query for data cleaning, DAX for measures).
- **Data Modeling:** Star Schema with a custom **Bridge Table** to resolve Many-to-Many cardinalities.
- **Advanced Analytics:** Built-in regression for forecasting, scatter plots for threshold detection, word clouds for text sentiment.

## Repository Structure
- `/screenshots`: Contains all dashboard preview images.
- `olist_dashboard.pbix`: Power BI file (uploaded if under GitHub file limits).
- `README.md`: Project overview, methodology, and key insights.

---
*Note: Raw datasets are not included. Data sourced from Olist Brazilian E-Commerce Public Dataset (Kaggle) and filtered to the common date range (Dec 2017 – May 2018) to ensure accurate time-series analysis.*
