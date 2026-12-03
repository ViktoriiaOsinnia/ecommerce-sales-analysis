# E-Commerce Sales Analysis: Traffic, Products and Users

End-to-end sales analytics project evaluating revenue KPIs, time dynamics, product categories, traffic channels, devices, and user behavior for an online furniture store over an 87-day period (**1 Nov 2020 – 26 Jan 2021**)[cite: 2].

🔗 **Links:** [Google Colab Notebook](https://colab.research.google.com/drive/1VsBGucb9vMoYN0Bk1f0J_ezqXt_HaLHo) • [Tableau Public](https://public.tableau.com/app/profile/viktoriia.osinnia/vizzes](https://public.tableau.com:9443/views/E-commerceSalesAnalysis_17919139398350/E-commercesales?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---

### 🎯 Business Objective
Identify key revenue drivers and evaluate how time seasonality, product pricing tiers, acquisition channels, device/OS segments, geography, and user subscription status impact conversion rates and order values[cite: 2].

### 🛠 Tech Stack & Methodology
* **SQL (Google BigQuery):** Joined 6 relational tables (`session`, `session_params`, `account_session`, `account`, `order`, `product`) into a single session-level dataset (`349.5k` raw rows; `331.6k` complete sessions after filtering out incomplete order logs from 27–31 Jan 2021)[cite: 2].
* **Python (`pandas`, `numpy`, `scipy`, `plotly`):** Data quality auditing, right-skewed distribution analysis (median vs. mean), correlation matrices, and non-parametric statistical hypothesis testing across segments[cite: 2].
* **Tableau:** Interactive visual reporting of KPIs, daily dynamics, and regional sales performance[cite: 2].

---

### 📊 Key Findings
* **Business Scale & Core KPIs:** Across **331.6k sessions**, the store generated **33.2k orders** (**10.02% conversion rate**), **~$31.7M in total revenue**, an **Average Order Value (AOV) of $953.26** (median **$445** due to right-skewed pricing), and **$95.54 revenue per session**[cite: 2].
* **Traffic Drives Revenue, Not Conversion:** Daily conversion rate remains highly stable around **10%** (staying within **9–11%** on 90% of days), while daily revenue fluctuates more than 3x (**$201k to $681k**) and strongly correlates with session volume (**r = 0.94**)[cite: 2].
* **Clear Temporal & Holiday Patterns:** Tuesday and Wednesday are the strongest days, whereas Sunday has **37% fewer sessions** than Tuesday[cite: 2]. Daily revenue in December was **21% higher** than in November, dropped by **~45%** during the holiday dip (22 Dec – 3 Jan), and showed two notable traffic spikes on **8 Dec ($681k)** and **6 Jan ($610k)**[cite: 2].
* **High-Ticket Products Dominate Revenue:** The top third of orders (**~$850+**) accounts for **~80% of total revenue**[cite: 2]. *Sofas & armchairs* generate **26% of revenue** from just **13% of orders**, while *Bookcases & shelving* act as high-volume entry items (**23% of orders**, **11% of revenue**)[cite: 2].
* **Uniform Segment Performance:** Conversion rates (~10%) and order values show no statistically significant differences across traffic channels, devices, operating systems, or user subscription status[cite: 2].
* **Geographic Concentration:** The **US contributes 44%** of revenue, the top 3 countries (**US, India, Canada**) generate **~61%**, and ~15 out of 100+ countries drive **80% of total revenue**[cite: 2].

---

### 💡 Business Recommendations
* **Focus on Traffic Acquisition:** Since conversion rate is stable across segments and revenue closely tracks sessions, scaling qualified traffic is the primary lever for revenue growth[cite: 2].
* **Optimize Assortment Strategy:** Prioritize marketing campaigns around high-margin premium categories (sofas, beds) while leveraging popular lower-priced items (bookcases) for customer acquisition[cite: 2].
* **Align Campaigns with Seasonality:** Plan inventory and ad spend around the weekly Tue–Wed peak, investigate the root causes of the **8 Dec** and **6 Jan** spikes, and account for the late-December holiday slowdown[cite: 2].
* **Prioritize Core Markets & Fix Tracking Gaps:** Concentrate expansion on the **US, India, and Canada** (investigating India's lower conversion rate), and resolve tracking issues causing `Undefined` traffic channels (6.1% of sessions) and `(not set)` countries[cite: 2].

---

### 📁 Repository Structure
```text
ecommerce-sales-analysis/
├── README.md                          # Project summary, methodology, key findings & recommendations
└── ecommerce_sales_analysis.ipynb     # Full BigQuery SQL query, Python EDA, Plotly charts & statistical tests
