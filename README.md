# Customer-Churn-Retention-Analysis
### Project Overview
This project analyzes customer behavior to identify key factors contributing to churn and segments customers based on their churn risk. Using exploratory analysis and a risk scoring approach, the project demonstrates how financial services can proactively identify customers at risk and prioritize retention efforts.

### Business Problem
Customer churn represents lost revenue and increased costs. Financial companies must understand why customers churn and which customers are most at risk to implement effective retention tactics.
This project addresses:
What customer behaviors are most strongly associated with churn?
How churn risk varies across customer segments.
How multiple churn signals can be used together to make risk tiers.

### Dataset
- 5,000 synthetic customer records
- Realistic behavioral and engagement features
#### Key Features
- Customer tenure (months)
- Monthly fee and transaction volume
- Average account balance
- Credit monitoring enrollment
- Support tickets (last 6 months)
- Late payments (last 12 months)
- Region
- Churn Indicator
#### Target Variable:
- churned (1 = churned, 0 = retained)

### Tools Used
#### Python
- pandas
- numpy
#### Tableau
- KPI reporting
- interactive dashboard
- Filtering

### Key Insights
- Customers with higher service issues (support tickets) churn at significantly higher rates.
- Newer customers are more likely to churn, showing the importance of early retention.
- Lower-balance customers show higher churn, while higher-value customers are more stable.
- The composite churn risk score shows strong discriminatory power, with churn rates increasing steadily across higher risk deciles.

### Tableau Dashboard
An interactive dashboard that was created to visualize churn drivers and risk segmentation, featuring:
- Churn KPIs
- Churn rate by tenure, support tickets, and account balance
- Churn rate by Risk score decile
- Filters for region and credit monitoring enrollment
