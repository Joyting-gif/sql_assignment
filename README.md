# sql_assignment

Evaluation of simple SQL queries focusing on database table creation and employee records.

## 📋 Project Description
This repository contains a collection of basic SQL scripts designed to evaluate simple relational database queries. It provides foundational schema setups and standard data manipulation operations for employee tracking systems.

## 🗂️ Repository Structure

| File Name | Description |
| :--- | :--- |
| **`SQL Create table.sql`** | Contains the initialization DDL scripts to set up the relational database tables. |
| **`Employee_Records.sql`** | Contains DML queries to insert, modify, and analyze employee records. |
| **`README.md`** | Project documentation and setup instructions. |

## ⚙️ Getting Started

### Prerequisites
To run these scripts, you need a relational database management system (RDBMS) such as:
* **MySQL**
* **PostgreSQL**
* **SQL Server**
* Any online SQL editor (e.g., SQLiteOnline)

### How to Use
1. **Create the Database Schema:** Run the contents of `SQL Create table.sql` first to create the necessary tables and primary keys.
2. **Execute Queries:** Run `Employee_Records.sql` to populate data and test evaluation queries.

### Practical Questions Covered

1.Write a SQL query to select all columns and rows from the Employees table.
```sql
SELECT * FROM Employees
```
2.Write a SQL query to find the names and email addresses of all employees who work in the department with DepartmentID = 101.
```sql
SELECT firstname,Lastname,Email FROM Employees WHERE DepartmentID=101
```
3.Write a SQL query to find the total number of employees in the Employees table.
```sql
SELECT DISTINCT COUNT(EmployeeID)[Total Employees] FROM Employees
```
4.Write a SQL query to find the details of employees who were hired in the year 2020.
```sql
SELECT * FROM Employees WHERE  YEAR(HireDate) ='2020'
```
5.Write a SQL query to update the salary of 'Jane Doe' to 90,000
```sql
UPDATE Employees SET Salary = 90000.00 WHERE FirstName = 'Jane' AND LastName = 'Doe'

SELECT salary FROM Employees WHERE FirstName='Jane' AND LastName='Doe' --To check
```






