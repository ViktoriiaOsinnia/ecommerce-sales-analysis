# E-Commerce Sales Analysis: Traffic, Products and Users

End-to-end sales analytics project evaluating revenue KPIs, time dynamics, product categories, traffic channels, devices, and user behavior for an online furniture store over 87 days (**1 Nov 2020 – 26 Jan 2021**).

🔗 **Links:** [Google Colab Notebook](https://colab.research.google.com/drive/1VsBGucb9vMoYN0Bk1f0J_ezqXt_HaLHo) • [Tableau Public](https://public.tableau.com:9443/views/E-commerceSalesAnalysis_17919139398350/E-commercesales?:language=en-GB&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

---

### 🎯 Business Objective
Identify key revenue drivers and evaluate how seasonality, product pricing tiers, acquisition channels, device/OS segments, geography, and user subscription status impact conversion rates and order values.

### 🛠 Tech Stack & Methodology
* **SQL (Google BigQuery):** Joined 6 relational tables (`session`, `session_params`, `account_session`, `account`, `order`, `product`) into a single session-level dataset (349.5k raw rows; 331.6k complete sessions after removing incomplete order logs from 27–31 Jan 2021).
* **Python (`pandas`, `numpy`, `scipy`, `plotly`):** Data quality auditing, right-skewed distribution analysis (median vs. mean), correlation matrices, and non-parametric statistical testing across segments.
* **Tableau:** Interactive visual reporting of KPIs, daily dynamics, and regional sales performance.

---

### 📊 Key Findings
* **Traffic drives revenue, not conversion:** Across 331.6k sessions and 33.2k orders (~$31.7M revenue, $953.26 AOV, $445 median order value), the daily conversion rate stays stable around 10% (9–11% on 90% of days), while daily revenue fluctuates more than 3x ($201k–$681k) and strongly correlates with session volume (r = 0.94).
* **High-ticket products generate most of the revenue:** The top third of orders (~$850+) brings ~80% of total revenue. Sofas & armchairs account for 26% of revenue from 13% of orders, whereas Bookcases & shelving act as high-volume entry items (23% of orders, 11% of revenue).
* **Concentrated markets with uniform segment conversion:** The US brings 44% of revenue and the top 3 countries (US, India, Canada) generate ~61%, while conversion rates (~10%) and order values show no statistically significant differences across traffic channels, devices, operating systems, or subscription status.

---

### 💡 Business Recommendations
* **Scale qualified traffic:** Since conversion is uniform across segments and revenue closely tracks session volume, traffic acquisition is the primary lever for revenue growth.
* **Prioritize premium categories and seasonal peaks:** Focus campaigns on high-margin categories (sofas, beds) using bookcases as entry products, while aligning ad spend with the Tue–Wed weekly peak and investigating the 8 Dec ($681k) and 6 Jan ($610k) traffic spikes.
* **Focus on core markets and fix tracking gaps:** Prioritize the US, India, and Canada (investigating India's lower conversion rate) and resolve analytics gaps causing Undefined traffic channels (6.1% of sessions) and (not set) countries.

---

### 📁 Repository Structure
```text
ecommerce-sales-analysis/
├── README.md                          # Project summary, methodology, key findings & recommendations
└── ecommerce_sales_analysis.ipynb     # Full BigQuery SQL query, Python EDA, Plotly charts & statistical tests               # Project summary, methodology, key findings & recommendations
└── ecommerce_sales_analysis.ipynb     # Full BigQuery SQL query, Python EDA, Plotly charts & statistical tests
