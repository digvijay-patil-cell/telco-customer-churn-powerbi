## Project Overview

Project Name : Telco Customer Churn Analysis  
Tool         : Power BI  
Domain       : Telecom Analytics  

Objective:
Analyze customer churn behavior and identify key factors impacting customer retention,
revenue loss, and customer lifetime value.

Approach:
- Imported and cleaned multi-table churn dataset
- Designed star schema data model (Fact → Dimensions)
- Created calculated columns and DAX measures
- Built interactive dashboards with slicers and drill-downs

Data Model:
- Fact Table  : Churn_Fact
- Dimensions : Customer, Contract, Services, Payment, Location
- Relationships:
  - One-to-Many (Dimension → Fact)
  - Single direction filtering
  - Optimized for performance

Key Metrics (DAX):
- Total Customers
- Churned Customers
- Churn Rate (%)
- Average Tenure
- Monthly Charges
- Revenue at Risk

Insights Generated:
- Month-to-month contracts have highest churn probability
- Customers without add-on services churn more frequently
- Higher charges + lower tenure = high churn risk
- Long-term contracts improve retention

Business Outcome:
- Enables identification of high-risk customers
- Supports data-driven retention strategies
- Helps reduce churn-related revenue loss