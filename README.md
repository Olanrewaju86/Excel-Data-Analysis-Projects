# Excel-Data-Analysis-Projects
Excel Data Cleaning, Pivot Analysis & Dashboard Portfolio

A collection of end-to-end Microsoft Excel data analytics projects demonstrating data cleaning, feature engineering, Pivot Table modeling, and executive KPI dashboard design.

Project 1: Netflix Content Catalog Analysis & Dashboard
File: Netflix Dataset.xlsx

Overview
Analyzed Netflix's global catalog of 8,807 titles (6,131 Movies and 2,676 TV Shows) to uncover content distribution trends, top-producing countries, maturity rating breakdowns, and release growth over time.

Data Cleaning & Preparation (Sheet1)

Standardized missing values in director and country fields into explicit "Unknown" categories to prevent blank grouping errors in Pivot Tables.

Split the raw duration text column into two structured fields—duration_minutes (numeric) and duration_unit (min vs. Seasons)—enabling accurate average runtime calculations (~69.85 average units across the dataset).

Verified 14 standardized fields (show_id, type, title, director, cast, country, date_added, release_year, rating, duration, listed_in, description, duration_minutes, duration_unit).

Key Analytical Insights (Pivot_Table & Dashboard)

Content Split: Movies make up 69.6% (6,131) of the catalog, while TV Shows account for 30.4% (2,676).

Top Content-Producing Countries: United States (2,818 titles), India (972), United Kingdom (419), Japan (245), and South Korea (199).

Peak Catalog Additions: Content additions peaked between 2017 and 2019, with 2018 recording the highest volume (1,146 titles added).

Dominant Maturity Ratings: Mature and teen-oriented ratings lead the catalog, led by TV-MA (3,207 titles), TV-14 (2,160), and TV-PG (863).

Prolific Directors: Highlighted top contributing directors including Rajiv Chilaka (19 titles), Raúl Campos & Jan Suter (18), and Marcus Raboy (16).

Project 2: Multi-Region Sales & Revenue Risk Analysis
File: SALES DATASET PROJECT.xlsx

Overview
Evaluated 300 B2B/retail orders (ORD1000–ORD1299) across four regions and three product categories (Food, Staples, Drinks) from 2023 to 2025 to track total revenue, regional performance, pricing benchmarks, and payment collection risk.

Data Structure & Modeling (Sheet1 & pivot)

Structured transactional order data across 10 core fields (Order_ID, Customer_Name, Region, Product, Category, Quantity, Unit_Price, Order_Date, Payment_Status, Total_Amount).

Built multi-dimensional Pivot Tables tracking revenue by region, category volume, average unit price by product, year-over-year sales growth, and payment status exposure.

Key Analytical Insights (pivot & Dashboard)

Headline KPIs: Generated $20,171,829 in total order value across 7,495 units sold, with an average order value of $67,239.43 and an average unit price of $2,652.34.

Revenue at Risk (Payment Status Breakdown):

Failed Payments: $7,753,975 (38.4% of total revenue / 33.3% of orders)

Paid Orders: $6,960,284 (34.5% of total revenue / 32.7% of orders)

Pending Payments: $5,457,570 (27.1% of total revenue / 34.0% of orders)

Takeaway: Over 65.5% ($13.21M) of billed order value sits in Failed or Pending status, flagging payment collection as a primary operational priority.

Regional Performance: West led all regions with $5,681,419, followed by North ($5,053,166), East ($4,941,097), and South ($4,496,147).

Category & Year-over-Year Trends: Food generated the highest revenue ($7,545,733 across 2,720 units), followed by Staples ($6,568,897) and Drinks ($6,057,199). Annual revenue surged from $2.19M in 2023 to $10.45M in 2024, with $7.52M recorded in 2025.

Tools & Excel Techniques Used

Data Cleaning & Transformation: Standardization of missing values, text-to-numeric feature extraction, date grouping.

Analysis & Aggregation: Multi-table Pivot Tables, calculated percentage shares, cross-tabulations (Region x Category).

Visualization: Interactive Excel Dashboards, KPI summary cards, and dynamic charts.
