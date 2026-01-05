# Restaurant Operations Analysis – Taste of the World Café

## Project Overview
This project simulates a real-world restaurant data analysis scenario. As a Data Analyst for the Taste of the World Café, I explored customer and menu data to understand menu performance, customer preferences, and operational insights. The project involved responding to a series of "orders" (data tasks) from the analyst team, simulating requests from various departments including Marketing, Product, Inventory, and Sales.  

## Objectives
- Identify top-performing and underperforming menu items.  
- Understand customer preferences and order patterns.  
- Analyze product pricing and factory production data.  
- Provide actionable insights to optimize operations and support decision-making.

## Tasks & Analysis

Below are the tasks assigned by the analyst team, along with my approach and analysis results.  

---

### **Task 1 – Compare Product Prices**
**Request:** Identify products with unit prices within 25 cents of each other.  

**Approach:**  
- Query the product table to find all pairs of products where the difference in unit price is ≤ $0.25.  
- Return a list of all matching product pairs.  

<img width="488" height="346" alt="image" src="https://github.com/user-attachments/assets/7944a11c-f837-4773-8007-e63674d8b0fe" />


---

### **Task 2 – Products vs. Average Price**
**Request:** List products from most to least expensive, along with difference from the average unit price.  

**Approach:**  
- Calculate the average unit price of all products.  
- Subtract the average from each product’s unit price to find the difference.  
- Sort products from highest to lowest price.  
 
<img width="805" height="175" alt="image" src="https://github.com/user-attachments/assets/88100a8a-4be3-4b4f-9537-c1b986c50279" />


---

### **Task 3 – Factory Production Overview**
**Request:** List factories, the products they produce, and the number of products per factory.  

**Approach:**  
- Join the factories and products tables.  
- Aggregate product counts by factory.  

<img width="501" height="336" alt="image" src="https://github.com/user-attachments/assets/4d778461-9762-4341-a274-88629620237d" />


---

### **Task 4 – Identify Lower-Priced Products for Wicked Choccy’s**
**Request:** Identify products priced lower than all products from Wicked Choccy’s, including their current factory.  

**Approach:**  
- Determine the unit price range for Wicked Choccy’s products.  
- Filter products from other factories that are lower priced than Wicked Choccy’s minimum price.  

**Screenshot:**  
*Insert screenshot of SQL query and results here*

---

### **Task 5 – Biggest Orders**
**Request:** List all orders over $200 and the total number of such orders.  

**Approach:**  
- Filter orders with total value > $200.  
- Count the number of qualifying orders.  

**Screenshot:**  
*Insert screenshot of SQL query and results here*

---

### **Task 6 – Using CTEs**
**Request:** Rewrite the factory production overview query (Task 3) using Common Table Expressions (CTEs) instead of subqueries.  

**Approach:**  
- Create a CTE to aggregate product counts per factory.  
- Select results from the CTE for clarity and reusability.  

**Screenshot:**  
*Insert screenshot of SQL query and results here*

---

### **Task 7 – Product Ranking per Order**
**Request:** Determine the most popular products in each order, ranked from 1 onward.  

**Approach:**  
- Count the quantity of each product in every order.  
- Use window functions (`RANK()` or `DENSE_RANK()`) to assign rank per order.  

**Screenshot:**  
*Insert screenshot of SQL query and results here*

---

### **Task 8 – Order Changes Over Time**
**Request:** Track order changes over time for each customer, including units per order and changes from previous orders.  

**Approach:**  
- Sort orders by customer and date.  
- Use window functions (`LAG()`) to calculate change in units from previous order.  

**Screenshot:**  
*Insert screenshot of SQL query and results here*

---

## Skills & Tools
- SQL (Joins, Aggregations, CTEs, Window Functions)  
- Data analysis and exploration  
- Customer and product behavior insights  
- Trend identification and reporting  

---

## Next Steps
- Extend analysis to identify seasonal trends in orders.  
- Integrate visualizations using Python (Pandas/Matplotlib) or Power BI.  
- Recommend menu adjustments based on product popularity and pricing insights.  
