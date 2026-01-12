# **Pricing & Discount Impact Analysis Dashboard**

**Tech Stack:** Python | Power BI | Power Query

## **Executive Summary**

Developed a pricing analytics dashboard to evaluate how discounts impact **sales volume, revenue, and profitability**. Transactional sales data was cleaned and analyzed using **Python and Power Query**, and visualized in **Power BI** to identify **profit leakage points, optimal discount ranges**, and **customer discount dependency**, enabling data-driven pricing decisions.

##**Business Problem**

Businesses often apply discounts to increase sales but lack visibility into whether discounts actually improve **profitability** or merely inflate **order volume**.

This project addresses the following questions:

- Do discounts increase **net profit** or only sales quantity?

- At what **discount level** does profit start leaking?

- Which products are **over-discounted** and at margin risk?

- Are customers becoming **discount-dependent**?

## **Methodology**

- **Data Cleaning:** Cleaned and standardized transactional sales data using Python and Power Query.

- **Data Transformation:** Engineered pricing-related features and structured data for Power BI analysis.

- **Feature Engineering:**

- Created discount slabs (No Discount, 1–10%, 11–20%, >20%).

- Calculated revenue, profit, profit margin %, and customer type (New vs Repeat).

- **Dashboard Design:**

- Built a one-page executive Power BI dashboard with KPIs and pricing insights.

- Visualized discount impact on revenue, profit, margins, and customer behavior.

  ## **Skills Demonstrated**

- **Data Analysis & Cleaning:** Python (Pandas), Power Query

- **Business Analytics:** Pricing sensitivity, margin analysis, revenue vs profit evaluation

- **Dashboarding & Visualization:** Power BI (KPI cards, conditional formatting)

- **Analytical Thinking:** Identifying profit leakage and behavioral thresholds

- **Storytelling:** Translating pricing data into actionable business insights

## **Results**

- Identified **1–10%** as the optimal discount range balancing demand and profitability.

- Revealed that discounts beyond **20%** consistently lead to **profit margin erosion.**

- Discovered a **high Discount Dependency Index (~65%)**, indicating customer conditioning.

- Flagged multiple products with **margin risk under deep discounting.**

- Delivered an **executive-ready Power BI dashboard** for pricing strategy evaluation.

## **Business Recommendations**

- Cap standard discounts at **10%** to protect profit margins.

- Avoid blanket promotions; apply **targeted discounts** based on product margin health.

- Replace deep discounts with **bundling or loyalty incentives** for high-risk products.

- Monitor **discount dependency** as an early indicator of long-term pricing risk.

## **Next Steps**

- Integrate real transactional or e-commerce data for live pricing evaluation.

- Add forecasting models to simulate profit impact of proposed discount strategies.

- Extend analysis to category-level and seasonal pricing optimization.

- Incorporate **Customer Lifetime Value (LTV)** to refine discount targeting.
