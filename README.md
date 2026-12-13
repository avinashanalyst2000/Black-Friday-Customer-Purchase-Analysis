# 🛍️ Black Friday Customer Purchase Analysis

![Tools](https://img.shields.io/badge/Tools-Excel%20%7C%20Python%20%7C%20Power%20BI-blue)
![Statistics](https://img.shields.io/badge/Statistics-Welch's%20t--test%20%7C%20ANOVA-green)
![Dataset](https://img.shields.io/badge/Records-550%2C068-orange)

## 📌 Project Overview
Black Friday generates massive retail transaction volumes across diverse customer demographics, cities, and product categories. This end-to-end Capstone Project analyzes **550,068 transaction records** across **5,891 unique customers** and **3,631 unique products** to uncover purchasing behavior, identify high-value customer segments, validate demographic hypotheses statistically, and deliver actionable business recommendations[cite: 7, 8].

---

## 🛠️ Tech Stack & Workflow
1. **Business Understanding & Planning:** Defined KPIs, analytical goals, and statistical hypotheses (`Business_Understanding_Final.pdf`)[cite: 7].
2. **Data Validation (Excel):** Performed data quality checks, missing value audits, duplicate verification, and created a structured Data Quality Log (`Black_Friday_Data_Excel_Analysis.xlsx`)[cite: 7].
3. **Data Cleaning, Feature Engineering & Statistical Testing (Python):** Built customer-level metrics (Total Spend, Transaction Count, CLV, Category Breadth), segmented customers, performed EDA, and executed Welch's t-tests and One-Way ANOVA (`Black_Friday_Analysis.ipynb`)[cite: 7, 8].
4. **Interactive Reporting (Power BI):** Designed a multi-page executive dashboard for dynamic filtering across demographics, cities, and product categories (`Black_Friday_Dashboard.pbix`)[cite: 7].

---

## 📊 Key Findings & Analytical Insights

### 1. Customer & Demographic Behavior
* **Gender Disparity:** Male customers account for ~75% of transactions (414,259 vs. 135,809) and spend **8.05% more per transaction** on average ($9,438 vs. $8,735)[cite: 8].
* **Core Age Group:** Customers aged **26–35** drive the highest total sales volume ($2.03B across 219,587 transactions), while the **51–55** age group records the highest average spend per transaction ($9,535)[cite: 8].
* **Marital Status:** Single customers generate higher overall revenue due to volume ($3.01B vs. $2.09B), though average transaction value is virtually identical between single ($9,266) and married ($9,261) shoppers[cite: 8].

### 2. Geographic & Product Performance
* **City Tiers:** **City B** leads in total revenue ($2.12B) and transaction count (231,173), whereas **City C** exhibits the highest average transaction value ($9,720 vs. $9,151 in City B and $8,912 in City A)[cite: 8].
* **Outlier Retention:** Using the `1.5 × IQR` rule (Upper bound: $21,400.50), **2,677 high-value transactions** were flagged and retained as legitimate premium purchases rather than data anomalies[cite: 8].

### 3. Customer Segmentation (Percentile-Based)
Customers were segmented using the 33rd ($308,203) and 67th ($866,756) percentiles of total spend[cite: 8]:
* **High Spend (Top 33%):** Avg. total spend of **$1.87M**, averaging **203.7 transactions** across **13.2 product categories**[cite: 8].
* **Medium Spend:** Avg. total spend of **$543.5K**, averaging **56.6 transactions** across **9.2 product categories**[cite: 8].
* **Low Spend:** Avg. total spend of **$186.7K**, averaging **20.9 transactions** across **6.6 product categories**[cite: 8].

---

## 📈 Power BI Dashboard Preview

### Executive Overview
![Executive Overview](images/dashboard_overview.png)

### Customer & Demographic Breakdown
![Customer Analysis](images/dashboard_customer.png)

### Product & City Category Performance
![Product & City Analysis](images/dashboard_product.png)

---

## 💡 Strategic Recommendations
1. **VIP Loyalty & Retention Program:** Target the **High Spend segment** (1,944 customers) with early Black Friday access and multi-category bundle discounts, as their high revenue is driven by purchase frequency and category breadth (~13 categories)[cite: 8].
2. **Tier-C Premium Positioning:** Focus high-ticket electronics and premium product promotions in **City C**, where average order value is highest ($9,720), while running volume-driven flash sales in **City B**[cite: 8].
3. **Cross-Selling to Medium Spenders:** Encourage Medium Spend customers (highest per-transaction average at $9,947) to expand their category breadth from ~9 to 12+ categories via personalized recommendations[cite: 8].

---

## 🚀 How to Run This Project
1. Clone this repository:
   ```bash
   git clone [https://github.com/your-username/Black-Friday-Customer-Purchase-Analysis.git](https://github.com/your-username/Black-Friday-Customer-Purchase-Analysis.git)
