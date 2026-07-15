# New Wheels: E-Commerce Business & Supply Chain Analytics

##  Project Overview
"New Wheels" is a vehicle resale company that recently launched an app providing an end-to-end service, from listing a vehicle on the platform to shipping it directly to the customer's location[cite: 4]. Over the past year, the company has experienced a steady dip in sales and a concerning drop in new customers, accompanied by critical customer feedback[cite: 4]. 

This project involves a comprehensive SQL-based analysis of the company's database to generate a quarterly business report for the CEO[cite: 4]. The analysis diagnoses the root causes of the declining metrics and provides actionable recommendations to improve operational health.

##  Tools & Technologies
* **Database:** Relational Database / SQLite
* **Language:** SQL (Window Functions, CTEs, Subqueries, Joins, Conditional Aggregation)
* **Domain:** E-Commerce, Supply Chain Logistics, Customer Success

## Dataset & Schema
The analysis is based on a relational database containing the following core tables[cite: 1, 3]:
* **`customer_t`**: Customer demographics and location (State, City)[cite: 1, 3].
* **`order_t`**: Order details, purchase dates, shipment dates, credit card types, discounts, and categorical customer feedback[cite: 1, 3].
* **`product_t`**: Vehicle details including maker, model, manufacturing year, and base price[cite: 1, 3].
* **`shipper_t`**: Shipper contact and identification details[cite: 1, 3].

##  Key Business Questions Addressed
This analysis answers critical leadership questions, including:
1. What is the quarter-over-quarter (QoQ) percentage change in net revenue?[cite: 2]
2. How does the percentage distribution of customer feedback change over time?[cite: 2]
3. What is the average time taken to ship placed orders in each quarter?[cite: 2]
4. Which vehicle makers are most preferred on a state-by-state basis?[cite: 2]
5. What is the correlation between applied credit card discounts and order volume?[cite: 2]

##  Key Insights Discovered
* **Severe Revenue Decline:** Net revenue experienced a continuous downward trend, culminating in a critical 20.13% quarter-over-quarter drop in Q4[cite: 4].
* **Critical Supply Chain Failure:** The average shipping time increased dramatically throughout the year, stretching from 57 days in Q1 to an average of 174 days in Q4[cite: 4].
* **Customer Dissatisfaction Spike:** Correlating directly with the shipping delays, the percentage of "Very Bad" customer ratings surged from 10.97% in Q1 to 30.65% in Q4[cite: 4].
* **Brand Preferences:** Chevrolet dominates the market as the overall top-preferred vehicle maker (83 customers), ranking #1 in key states like California and Arizona[cite: 4].

##  Business Recommendations
* **Optimize Logistics:** Immediate intervention is required in the supply chain to address the 174-day Q4 shipping delay. Partnering with more reliable shippers and utilizing predictive analytics for peak seasons is highly recommended[cite: 4].
* **Improve Customer Retention:** Launch targeted interventions to address the root causes of the Q4 feedback crash, focusing on after-sales service and delivery communication[cite: 4].
* **Targeted Marketing:** Capitalize on top-performing states (California, Texas, Florida) and high-preference brands (Chevrolet, Ford) to stabilize revenue generation in upcoming quarters[cite: 4].
