Welcome to the Credit-Card-Consumption wiki!

Overview
The Customer Spend Analysis project explores various factors contributing to customer spending behaviors, repayment patterns, and yearly trends for different product categories across various cities. The analysis leverages data processing, grouping, and visualization techniques to provide valuable insights for business decision-making.

Key Findings
Age Group with Maximum Spend

The customers were grouped into age bins for the analysis:
18-31
31-43
43-55
55-67
67-79
The analysis shows that the 43-55 age group spends the most, with a total spend of ₹80,737,505.37.
Top 10 Customers in Terms of Repayment

The top customers who repaid the most are:
A60: ₹10,428,573.54
A61: ₹8,617,285.78
A44: ₹8,227,149.65
Yearly Spend on Products by City

The dataset was grouped by City, Product Type, and Year to calculate the total spend for each product type (e.g., FOOD, MOVIE TICKET, AIR TICKET) across various cities.
This analysis provides a breakdown of yearly spend trends for different product categories, offering insights into which product types are popular in which cities.
Data Preparation and Analysis
Data Grouping by Age and Spend

The customers were categorized into age bins, and their spending amounts were summed to determine which age group spent the most.
Top Repayment Customers

Using the .groupby() function, customers with the highest repayment amounts were identified, and the top 10 were extracted.
Yearly Spend Trends by City

The groupby() function was also used to group the data by City, Product Type, and Year to calculate yearly spending for various products across different cities.
Visualizations
Visualizations provide key insights into the data and help to understand trends better. For example, below is a code snippet to generate a plot of yearly spend on FOOD products across different cities:

python
Copy
import matplotlib.pyplot as plt
import seaborn as sns

# Example: Plotting spend on 'FOOD' across cities by year
sns.lineplot(data=df8[df8['Type'] == 'FOOD'], x='Year', y='Spend_Amount', hue='City')
plt.title("Yearly Spend on Food Across Cities")
plt.xlabel('Year')
plt.ylabel('Spend Amount')
plt.show()
This will generate a line chart that visualizes how the spending on FOOD has changed over the years for each city.

Getting Started
Prerequisites
Ensure the following packages are installed:

Python 3.x
pandas
numpy
matplotlib
seaborn
