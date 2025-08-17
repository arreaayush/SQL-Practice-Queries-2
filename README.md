# SQL Basics – Practice Set 2  

This repository contains a collection of 10 beginner-to-intermediate SQL practice questions along with the sample table structures required to solve them.  
It is designed to help learners strengthen their SQL fundamentals such as `SELECT`, `WHERE`, `GROUP BY`, `HAVING`, `JOIN`, `ORDER BY`, and aggregate functions.  

---

## 📂 Tables Used  

### 1. Customers  
| Column       | Type         | Description              |
|--------------|-------------|--------------------------|
| CustomerID   | INT (PK)     | Unique customer ID       |
| CustomerName | VARCHAR(100) | Name of the customer     |
| City         | VARCHAR(50)  | City of the customer     |
| Country      | VARCHAR(50)  | Country of the customer  |

### 2. Orders  
| Column     | Type         | Description                  |
|------------|-------------|------------------------------|
| OrderID    | INT (PK)     | Unique order ID              |
| CustomerID | INT (FK)     | Links to Customers table     |
| OrderDate  | DATE         | Date of the order            |
| Amount     | DECIMAL(10,2)| Order amount                 |

### 3. Products  
| Column     | Type         | Description                  |
|------------|-------------|------------------------------|
| ProductID  | INT (PK)     | Unique product ID            |
| ProductName| VARCHAR(100) | Name of the product          |
| Price      | DECIMAL(10,2)| Price of the product         |
| Category   | VARCHAR(50)  | Category of the product      |

---

## 📝 Questions (Set 2)

1. Retrieve all customers who are from **India**.  
2. List the top 3 most expensive products.  
3. Find all orders placed in **2023**.  
4. Show the total number of customers in each **country**.  
5. Get the average order amount for each customer.  
6. List customers who have placed more than **2 orders**.  
7. Find the product(s) with the highest price in each category.  
8. Display all customers along with their orders (including customers with no orders).  
9. Show the top 2 customers who spent the most on orders.  
10. Find the number of orders placed per **month** in 2023.  

---

## 🎯 Purpose  

This practice set is intended for beginners who want to revise SQL basics and strengthen their query-writing skills with **realistic examples**.  

---
