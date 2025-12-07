# 🛒 Retail Sales Optimization Dashboard (Excel)

## Project Overview

This project focuses on conducting a comprehensive business analysis of retail sales data to identify key performance drivers, segment performance, and profitability issues. The goal was to transform raw transactional data into a dynamic, interactive dashboard that delivers **actionable insights** for strategic business optimization.

**Dataset:** Superstore Sales Dataset (Simulated Retail Transactions)
**Tools:** Microsoft Excel

---

## 🛠️ Skills Demonstrated

This project showcases core competencies essential for a Data Analyst role:

* **Data Cleaning & Preparation:** Standardizing formats, handling data types (dates, currency), and feature engineering (calculating Profit Margin, Year, Month).
* **KPI Design & Definition:** Defining and calculating critical Key Performance Indicators (KPIs) including **Total Revenue, Gross Margin %, Total Customer Count, and Year-over-Year (YoY) Growth**.
* **Data Modeling:** Structuring data using multiple **Pivot Tables** to efficiently power dashboard visuals and calculations.
* **Interactive Dashboarding:** Creating a user-friendly, dynamic interface using Pivot Charts, **Slicers (Filter Controls)**, and conditional formatting to enable real-time analysis.
* **Business Analysis & Storytelling:** Translating complex numerical trends into clear, concise, and **actionable business recommendations**.

---

## 📈 Key Findings & Actionable Recommendations

The analysis identified key areas of underperformance and overperformance, leading to the following strategic recommendations:

| Finding | Recommendation (Actionable Outcome) |
| :--- | :--- |
| **Profitability Crisis in Furniture:** The **'Tables' sub-category** consistently shows a **negative profit margin**, indicating unsustainable costs or pricing strategies. | **Action:** Implement an immediate **Cost-of-Goods-Sold (COGS) review** for 'Tables' and initiate a supplier negotiation strategy. If profitability cannot be restored within 90 days, recommend immediate product line discontinuation. |
| **Regional Disparity:** The **West Region** drove the highest **YoY Revenue Growth (12.5%)** with strong Gross Margins, significantly outpacing the underperforming Central region. | **Action:** Dedicate a deep-dive analysis into the successful marketing and sales strategies of the West Region and pilot them for implementation in the Central region to boost market share. |
| **Inefficient Order Processing:** The **Average Sales Amount Per Order is low** for the 'Office Supplies' category, suggesting high handling costs for low-value transactions. | **Action:** Introduce **"Bulk Starter Packs"** for high-volume office supplies to increase the Average Order Value (AOV) and improve the cost efficiency of fulfillment per transaction. |

---

## 🖼️ Dashboard & File Structure

The final deliverables are organized as follows:

### Dashboard Snapshot

![Retail Sales Optimization Dashboard](dashboard_screenshot.png)

* **KPI Cards:** Revenue, Gross Margin %, Total Customers, and YoY Growth are displayed prominently at the top with conditional formatting.
* **Visuals:** Time-series trends (YoY comparison), Revenue by Product Category, and Segment/Region profitability analysis.

### Repository Files

* `/Data/cleaned_superstore_data.xlsx`: The prepared dataset used as the source for all Pivot Tables.
* `Superstore-Dashboard-Retail-Sales.xlsx`: The master file containing all sheets (`Cleaned Data`, `Pivot Tables`, `Dashboard`).
* `insights_report.pdf`: A PDF export of the final analysis, summarizing the findings and recommendations.