# Task 2 

# Project Title:
**E-Commerce Database - Data Insertion, NULL Handling, DML Operations**

# Tools Used:
- MySQL 8.0 (Community Server)
- MySQL Workbench
- OS: Windows 11


## 🧩 Description:
In this task, we worked on data insertion, handling NULL values, setting default values, and using DML operations (`INSERT`, `UPDATE`, `DELETE`).


# SQL Operations Performed:

  1. Data Insertion
- Inserted rows into `Customers`, `Categories`, `Products`, `Orders`, `OrderDetails`, `Payments`.
- Some rows were inserted with **NULL** values (e.g. missing phone number, product stock).

  2. Update Queries
- Filled NULL values in `Customers.Phone`, `Products.Description`, `Products.Stock`, etc.
- Used `SET SQL_SAFE_UPDATES=0;` to allow updates without primary keys.

  3. Delete Queries
- Deleted entries from:
  - `OrderDetails` (foreign key-dependent table)
  - `Products` (after deleting dependent rows)
  - `Customers`, `Orders`, and `Products` where data was null.
 
 #  Errors Faced: 
# Error Code: 1451 - Cannot delete or update a parent row
```sql
  delete from Products where ProductName = 'Football' and CategoryID = 5;

Reason:
The product was already used in the orderdetails table (foreign key constraint).

Resolve error:
First, delete related rows in the order details where that ProductID exists.
Then, delete the row from the product table.



 
