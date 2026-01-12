# [PowerBI] E-COMMERCE SALES DASHBOARD
## 📖 Project Overview 
This project presents an interactive Power BI dashboard designed to analyze 3-year sales performance for an e-commerce retail business. By consolidating data across multiple dimensions (Time, Customer, and Product), this report enables managers and stakeholders to identify revenue trends, evaluate customer retention strategies, and uncover profitability gaps to drive data-driven decisions.

## 🎯 Business Goals
***1. Overall business performance*** 
- Monitor critical KPIs including Total Sales, Profit, Revenue, and Year-over-Year (YoY) growth.
- Identify seasonal sales trends to support strategic planning and forecasting.

***2. Understand your customer  to optimize retention and lifetime value***
- Identify high-value customer segments to prioritize care and up-selling.
- Understand different needs and demands in different categories/industries to tailor product offerings.
- Determine returning customer rate to optimize loyalty programs.

***3. Analyze product performance to optimize inventory***
- Identify best-selling and high-margin products as well as bottom ones to understand the gaps
- Track the quantity sold to prevent both stockouts and overstocking.
- Understand the contribution of each product category to total profit.


***4. Track regional performance to target marketing campaigns effectively***
- Analyze countries with high vs low profit/revenue to best allocate distribution strategies.
- Compare sales between areas to take advantage of market expansion opportunities.

## 🛠 Skills Performed
- **ETL & Data Cleaning:** Extracted raw data from Excel, transformed and cleaned data using Power Query.
- **Data Modeling:** Built a Star Schema model, managing one-to-many relationships between Fact_sales and Dimension tables.
- **DAX Analysis:** Created measures for KPIs, Time Intelligence (YoY, YTD), Customer Retention, and Ranking.
- **Data Visualization:** Designed interactive charts, utilized bookmarks, page navigation, and conditional formatting for seamless user experience.

## 📊 Dashboard
### 1. Retail Sales Performance Page
![Retail Sales Dashboard](./dashboard/overview.png)

- *Electronics Dominance*: The Electronics category is the powerhouse of the business, contributing 50.01% of total sales. Notably, 3 out of the top 5 best-selling products belong to this category. We can create tailored product bundles (bulk packages) specifically targeting Tech and Retail corporate clients to secure stable, high-volume recurring orders.

- *Balanced Industry Revenue*: Tech and Retail sectors are the top revenue drivers, sharing a nearly equal portion of total sales (23.55% and 22.56% respectively), indicating a strong market fit in these industries.

- *US Market Lead*: The United States consistently generates the highest sales volume compared to other regions while Singapore was the lowest. We should investigate the reasons for this discrepancy, given that Singapore is a developed, tech-savvy market with strong consumer purchasing power.

- *Peak Profitability*: 2024 achieved the highest profit levels, with Quarter 2 & Quarter 4 being the strongest periods (£792K and £791K). This contrasts with 2022 and 2023, where sales peaked primarily in Q4. This surge in Q4 is likely driven by big shopping events like Black Friday, Boxing Day, and end of financial year holidays. 

- *Seasonal Buying Behavior*: Profit shows a clear seasonal pattern: a dip in March (£634K) followed by a steady recovery starting May (£763K) and peaking in November (£931K). To counter the significant profit dip in March, launch a mid-season promotional campaign or bundle slow-moving items to stimulate demand during this low period.

### 2. Customer Analysis
![Retail Sales Dashboard](./dashboard/customer.png)
- *Returning Customer %*: reached 100% in 2023 & 2024 while New Customers dropped to 0. Prove that customer loyalty is excellent (the 2022 cohort kept buying for 3 years), but acquisition strategy is frozen. We need to restart marketing campaigns immediately to bring in fresh customers, otherwise, the business will stop growing.

- *Active customers* decreased slightly from 293 to 289 despite high retention. This shows that natural churn is slowly depleting the customer base without new inflows. We need to launch a Referral Program so these loyal customers can introduce new users to fill the gap.

- *Electronics buyers* contribute ~50% of Average Revenue per Customer every year, prove that this is our "High-Value" segment with the strongest purchasing power. Besides, *Tech and Retail* industries also maintain the highest number of active customers (~70 each). We need to classify these customers as VIPs and offer them exclusive perks or "Buy Now Pay Later" options to encourage higher average order value.

- The US leads with 59 active customers, aligning with its top sales performance. So we need to focus on their demographics to build an "Ideal Customer Persona" and target lookalike audiences for future campaigns.

### 3. Product and Profitability Page
![Retail Sales Dashboard](./dashboard/product.png)
- *Electronics and Accessories* contribute the majority of total profit, accounting for approximately 80–85% of overall profitability across all years.

- *Quantity Sold* shows stable demand over time with peak sales in Q2 (especially 1395 in 2024), however, higher sales volume does not always lead to higher profit. For example, volume growth driven by Home products weakens overall profitability due to low or negative margins and profit increases more effectively when sales growth comes from Electronics and Accessories.

  **Recommendation**: Reposition Home products as traffic or bundle-driven items rather than profit drivers. Align inventory planning with category-level demand and regional insights to avoid dead stock and excessive discounting.

- Focus on top 10 and bottom 10 products to optimize profit in the future. Persistently unprofitable Home products should be reviewed, bundled, or removed to prevent capital loss and inefficient inventory usage.# ecommerce-powerbi-dashboard
