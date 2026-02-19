Smart Retail RFM Customer Segmentation Analysis
📌 Project Overview

This project analyzes an online retail dataset to understand customer purchasing behavior using RFM (Recency, Frequency, Monetary) analysis.

The objective is to segment customers based on transaction patterns and generate actionable business insights to support CRM, retention, and revenue optimization strategies.

📂 Dataset Information

Dataset: Online Retail Dataset

Total cleaned transactions: 392,692

Total customers analyzed: ~4,300

Country focus: Primarily United Kingdom

Time period: 2010–2011

Features Used:

InvoiceNo

InvoiceDate

Quantity

UnitPrice

CustomerID

Country

🧹 Data Preparation

The following preprocessing steps were applied:

Removed cancelled transactions (negative quantities)

Removed rows with missing CustomerID

Created a new feature:

TotalPrice = Quantity × UnitPrice


Converted InvoiceDate to datetime format

Aggregated transactions at the customer level

📊 RFM Analysis

RFM metrics were calculated as:

Recency (R): Number of days since the last purchase

Frequency (F): Number of unique invoices per customer

Monetary (M): Total spending per customer

Customers were scored from 1 to 4 using quartile-based segmentation.

Example RFM scores:

444 → High-value, active, loyal customer

111 → Low-value, inactive customer

🏷 Customer Segmentation

Customers were grouped into the following business segments:

Segment	Description
Champion	Recent, frequent, and high-spending customers
Loyal Customer	Consistent buyers with strong engagement
Potential Loyalist	Recently active with growth potential
At Risk	Previously valuable but declining activity
Hibernating	Inactive, low-frequency customers
Lost	Long inactive and low-value customers
💰 Revenue Contribution by Segment

Revenue distribution across segments:

Champion → 50.9%

Loyal Customer → 23.0%

At Risk → 11.8%

Hibernating → 5.9%

Potential Loyalist → 5.6%

Lost → 2.8%

Key Insight:

Although Champion customers represent a relatively small portion of the customer base (~14%), they generate over 50% of total revenue.

This demonstrates a strong value concentration consistent with the Pareto principle.

🔥 Key Business Insights

Revenue is highly concentrated among top-tier customers.

Loyal + Champion segments generate approximately 74% of total revenue.

At Risk customers represent a critical retention opportunity.

A significant number of customers are inactive (Hibernating + Lost), indicating potential churn issues.

🎯 Strategic Recommendations

Implement VIP programs for Champion customers

Upsell and cross-sell to Loyal customers

Launch reactivation campaigns for At Risk customers

Optimize marketing budget by prioritizing high-value segments

🛠 Technologies Used

Python

Pandas

Matplotlib

Jupyter Notebook

📈 Project Outcome

This project demonstrates:

Data cleaning and preprocessing

Feature engineering

RFM-based customer segmentation

Revenue contribution analysis

Business insight generation

Strategic CRM recommendations

👤 Author

Gülveren Canpolat
Customer Analytics & Data Analysis Project