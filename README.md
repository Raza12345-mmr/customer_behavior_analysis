# customer_behavior_analysis
An end-to-end data analytics project analyzing customer shopping behavior. It uses Python for cleaning and feature engineering, SQL server for advanced segmentation and business queries, and Power BI for an interactive dashboard. Finally, findings are summarized into a presentation and documented on GitHub to showcase the full analytics lifecycle.
Customer Shopping Behavior Analysis
An end-to-end data analytics project exploring consumer purchasing behavior to identify sales trends, customer segments, and revenue drivers for retail optimization.
📌 Project Overview
This project simulates a real-world corporate analytics workflow to answer critical business questions regarding customer demographics, subscription impact, discount effectiveness, and repeat purchase patterns.
Objective: Clean, model, and analyze retail shopping data to uncover actionable insights for targeted marketing and customer retention.
Tech Stack: Python (Pandas, SQLAlchemy) | Microsoft SQL Server (T-SQL) | Power BI | DAX | Git
🏗️ Workflow & Architecture
1. Data Cleaning & Feature Engineering (Python)
Handled missing review ratings by imputing category-specific medians rather than global averages.
Standardized database schema using snake_case column naming conventions.
Engineered key analytical features:
age_group: Segmented customer age distribution using quantiles.
purchase_frequency_days: Converted textual frequencies into numeric intervals.
Eliminated redundant promotional features to reduce multicollinearity.
2. Database Integration & Analysis (SQL Server / T-SQL)
Loaded cleaned datasets directly into Microsoft SQL Server via SQLAlchemy and pyodbc.
Executed advanced T-SQL queries focusing on:
Customer Segmentation: Classifying users into New, Returning, and Loyal tiers using CTEs and CASE statements.
Category Leadership: Ranking top products per category using window functions (ROW_NUMBER() OVER (PARTITION BY ...)).
Revenue Attribution: Evaluating demographic spending patterns and comparing subscriber vs. non-subscriber revenue contributions.
3. Interactive Visualization (Power BI)
Created DAX measures for core KPIs: Total Customers, Average Purchase Value, and Average Review Rating.
Built interactive dashboards featuring:
Revenue & sales volume breakdown across product categories and age brackets.
Subscription status distribution via dynamic donut charts.
Multi-dimensional filtering using custom button and list slicers (Gender, Shipping Type, Category).


📊 Key Business Insights
Loyalty & Repeat Buyers: High repeat purchase rates present an untapped conversion opportunity, as a majority of frequent buyers remain unsubscribed.
Demographic Drivers: Young adult and middle-aged demographics account for the largest revenue share.
Shipping Preference: Express shipping correlates with higher average order values, signaling strong demand for expedited delivery services.
