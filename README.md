# customer_behavior_analysis



-> Project Overview :

This project demonstrates an end-to-end data analytics pipeline using Python, Snowflake, and Power BI. The goal is to analyze customer order data, perform exploratory data analysis (EDA) and transformations, load the processed data into Snowflake, and build interactive dashboards for business insights.

-> Dataset :

Source: Customer Behavior CSV file
Format: .csv
Content: Customer details, order information, product data, and transaction values


-> Tools & Technologies Used :

Python (Pandas, NumPy)
Google Colab (EDA & transformations)
Snowflake (Cloud data warehouse)
Snowflake Connector for Python
pandas_write (DataFrame → Snowflake)
Power BI (Data visualization & dashboarding)

-> Project Workflow :

1️⃣ Data Ingestion
Loaded the Customer Order CSV file into Google Colab using Pandas.
Performed initial data inspection and schema validation.

2️⃣ Exploratory Data Analysis (EDA)
Analyzed data distributions, trends, and missing values.
Identified outliers and data quality issues.
Generated summary statistics and insights.

3️⃣ Data Cleaning & Transformation
Handled missing and inconsistent values.
Converted data types for analytical accuracy.
Created derived columns to support analysis.

4️⃣ Data Loading into Snowflake
Established connection using Snowflake Connector for Python.
Used pandas_write to load transformed DataFrames into Snowflake tables.
Verified successful data ingestion and table creation.

5️⃣ Data Visualization
Connected Power BI directly to Snowflake.
Imported curated tables for reporting.
Built interactive dashboards.


Customer Behavior Dashboard – Key Insights :

1. Displays 3.9K total customers, providing an overview of the customer base.
2. Shows an average purchase amount of $59.76, indicating typical customer spending behavior.
3. Highlights an average customer review rating of 3.75, reflecting overall customer satisfaction.
4. Analyzes subscription status, showing that 73% of customers are non-subscribers and 27% are subscribers.
5. Presents revenue by product category, with Clothing generating the highest revenue, followed by Accessories, Footwear, and Outerwear.
6. Visualizes sales volume by category, helping identify top-performing and low-performing product segments.
7. Breaks down revenue by age group, revealing that Young Adults and Middle-aged customers contribute the highest revenue.
8. Compares sales across age groups and gender, showing purchasing trends between male and female customers.
9. Includes interactive filters for Gender, Subscription Status, Discount Applied, and Category to enable dynamic analysis.
10. Designed to support data-driven decision-making by identifying customer segments, purchasing patterns, and revenue drivers.


Dashboard :


<img width="990" height="493" alt="Customer Behavior Dashboard" src="https://github.com/user-attachments/assets/7f28af34-8a2d-45b3-b697-61133e5d044a" />




Key Learnings :

1. End-to-end data analytics workflow
2. Python-based EDA and transformation
3. Cloud data warehousing using Snowflake
4. Data integration between Snowflake and Power BI
5. Building business-focused dashboards


Author :

Sparsh Agarwal
(Data Engineering Enthusiast)
