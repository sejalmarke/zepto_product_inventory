# zepto_product_inventory
Zepto Product Inventory is a mini database management project where I designed an inventory system to store, update, and manage product details using SQL.

Zepto Product Inventory – Database Management Project
A simple and clean inventory management system designed to simulate how quick-commerce companies like Zepto, Blinkit, BigBasket manage their product database.
This project helps to understand how to design and manage a real inventory system using SQL / Microsoft Access.

 Project Overview

The Zepto Product Inventory System stores and manages all information related to products, including:

-Product Name
-Category
-Stock Quantity
-Price
-Supplier

Status (In-Stock / Low-Stock / Out-of-Stock)

The project includes CRUD operations (Create, Read, Update, Delete) and a sample query to analyze inventory.

   FEATURES
✅ 1. Product Master Table

Contains clean and structured fields:

-Product ID
-Product Name
-Product Category
-Quantity
-Price
-Supplier Name
-Added Date

✅ 2. Inventory Operations

-Add new products
-Update existing product details
-Delete products
-Search products

✅ 3. Stock Monitoring

-Automatically identify
-Low-stock products
-Out-of-stock products
-Expensive or budget-friendly items

✅ 4. SQL Query Included

Example:

SELECT ProductName, Category, Quantity
FROM ProductInventory
WHERE Quantity < 10;
This helps in identifying low-stock items.

🧠 Skills Demonstrated

Database Design
SQL Queries
Data Normalization
CRUD Operations
Data Cleaning & Validation
Real-world inventory workflow understanding

📊 ER Diagram (Simple Schema)
ProductInventory
-------------------------
ProductID (Primary Key)
ProductName
Category
Quantity
Price
Supplier
AddedDate

📁 Project Structure
📦 Zepto_Product_Inventory
 ┣ 📄 README.md
 ┣ 📄 product_inventory.xlsv 
 ┣ 📄 product_inventory.csv    


🙋‍♀️ Author
Sejal Marke
IT Engineering Graduate | Learning SQL, Data Analysis & BI Tools
Focused on improving problem-solving and real-world data skills.
