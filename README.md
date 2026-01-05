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

**Request 2:** Rewrite the factory production overview query using CTEs instead of subqueries.  

<img width="631" height="311" alt="image" src="https://github.com/user-attachments/assets/386512d5-87f1-46c2-a47c-518a8679e5c5" />


---

### **Task 4 – Identify Lower-Priced Products for Wicked Choccy’s**
**Request:** Identify products priced lower than all products from Wicked Choccy’s, including their current factory.  

**Approach:**  
- Determine the unit price range for Wicked Choccy’s products.  
- Filter products from other factories that are lower priced than Wicked Choccy’s minimum price.  

<img width="530" height="278" alt="image" src="https://github.com/user-attachments/assets/ed23b527-3808-4f78-9d3f-ed4e50e3ef12" />


---

### **Task 5 – Biggest Orders**
**Request:** List all orders over $200 and the total number of such orders.  

**Approach:**  
- Filter orders with total value > $200.  
- Count the number of qualifying orders.  

<img width="659" height="528" alt="image" src="https://github.com/user-attachments/assets/f07d607c-4cda-4937-bde6-9047f246a6d1" />


**A list of TOP 1% Orders**
<img width="623" height="324" alt="image" src="https://github.com/user-attachments/assets/0255b593-4c3c-46bc-8476-21a09df1cb95" />

---
### **Task 7 – Product Ranking per Order**
**Request:** Determine the most popular products in each order, ranked from 1 onward.  

<img width="507" height="161" alt="image" src="https://github.com/user-attachments/assets/94942557-3b6d-47a9-bf66-db6647a4e3b2" />




