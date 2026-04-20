\# 📊 Olist E-Commerce Operational Performance Analysis

\*\*An End-to-End BI Solution: SQL Engineering to Executive Dashboarding\*\*



\## 📌 Project Objective

\*\*Challenge:\*\* Olist (the largest Brazilian marketplace) handled 100K+ orders across a fragmented 9-table relational database, making it difficult for leadership to track YOY growth and logistics bottlenecks.

\*\*Action:\*\* Developed a centralized \*\*PostgreSQL\*\* data warehouse with optimized indexing and engineered a 5-page high-fidelity \*\*Power BI\*\* dashboard to provide 360° business visibility.

\*\*Result:\*\* Enabled real-time tracking of \*\*$14.21M Revenue\*\* and a \*\*93.23% On-Time Delivery Rate\*\*, while pinpointing specific regional logistics failures in the South America region.



\---



\## 🛠️ Technical Stack

\* \*\*Database Engine:\*\* PostgreSQL (Schema Design \& Data Engineering)

\* \*\*BI Tool:\*\* Power BI (DirectQuery \& Star Schema Modeling)

\* \*\*Languages:\*\* SQL (Complex Joins, CTEs, Views) \& DAX (Time Intelligence)

\* \*\*Design:\*\* Advanced UI/UX with a "Layered Executive" design system.



\---



\## 🏗️ Data Engineering \& ETL (The SQL Layer)

To ensure the dashboard was performant and accurate, I moved the logic to the \*\*Database Layer\*\*:

\* \*\*Semantic Layer:\*\* Created a unified `bi\_fact\_sales` view consolidating Sales, Payments, Products, and Reviews.

\* \*\*Performance Tuning:\*\* Implemented \*\*B-Tree Indexing\*\* on `order\_id` and `customer\_id` to ensure sub-second report filtering.

\* \*\*Feature Engineering:\*\* \* Built a custom \*\*"Is Late" logic\*\* to flag orders exceeding the estimated delivery date.

&#x20;   \* Integrated a \*\*translation map\*\* to convert 70+ Portuguese categories into English for international stakeholders.

&#x20;   \* Engineered a \*\*Review De-duplication\*\* logic using `DISTINCT ON` to ensure data integrity.



\---



\## 📊 Core KPI Metrics

\* \*\*Total Revenue:\*\* $14.21M (Tracking \*\*253.07% YOY Growth\*\*)

\* \*\*Average Order Value (AOV):\*\* $144.01

\* \*\*Customer Satisfaction:\*\* 4.03/5.00 Average Rating

\* \*\*Logistics Efficiency:\*\* 93.23% On-Time Delivery Rate

\* \*\*Market Reach:\*\* 95.42K Unique Customers



\---



\## 💡 Strategic Business Insights

\* \*\*Revenue Concentration:\*\* Identified that the \*\*Top 3 Categories\*\* generate over 25% of total revenue, suggesting a need for category diversification.

\* \*\*Logistics Risk:\*\* Discovered a 12% revenue-at-risk in specific Brazilian states due to carrier delays exceeding 15 days.

\* \*\*Customer Loyalty:\*\* Correlated high delivery speeds with 5-star ratings, proving that logistics speed is the #1 driver of customer sentiment.



\---



\## 📷 Dashboard Preview

\### \*\*Executive Overview\*\*

> \*Designed for high-level monitoring of growth and operational health.\*

!\[Overview Dashboard](screenshots/overview.png)



\### \*\*Delivery \& Logistics Deep-Dive\*\*

> \*Tracking late % by state and average delivery days by category.\*

!\[Logistics Dashboard](screenshots/delivery\_logistics.png)



\---



\## 📂 Repository Structure



\* `📁 dataset/` : All raw cleaned csv data files.

\* `📁 sql\_scripts/` : Schema setup, Indexing, and Business Views.

\* `📁 dashboard/` : The `.pbix` file for Power BI.

\* `📁 screenshots/` : Visual documentation of all 5 report pages.

\* `README.md` : Project documentation and impact summary.



\---



\## 👤 Connect with Me

\* \*\*Sushil Sonawane\*\* — \[LinkedIn](https://linkedin.com/in/sushil-sonawane) | \[GitHub Profile](https://github.com/Sushil-17)

