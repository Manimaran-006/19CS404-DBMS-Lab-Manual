# Experiment 2: DDL Commands

## AIM
To study and implement DDL commands and different types of constraints.

## THEORY

### 1. CREATE
Used to create a new relation (table).

**Syntax:**
```sql
CREATE TABLE (
  field_1 data_type(size),
  field_2 data_type(size),
  ...
);
```
### 2. ALTER
Used to add, modify, drop, or rename fields in an existing relation.
(a) ADD
```sql
ALTER TABLE std ADD (Address CHAR(10));
```
(b) MODIFY
```sql
ALTER TABLE relation_name MODIFY (field_1 new_data_type(size));
```
(c) DROP
```sql
ALTER TABLE relation_name DROP COLUMN field_name;
```
(d) RENAME
```sql
ALTER TABLE relation_name RENAME COLUMN old_field_name TO new_field_name;
```
### 3. DROP TABLE
Used to permanently delete the structure and data of a table.
```sql
DROP TABLE relation_name;
```
### 4. RENAME
Used to rename an existing database object.
```sql
RENAME TABLE old_relation_name TO new_relation_name;
```
### CONSTRAINTS
Constraints are used to specify rules for the data in a table. If there is any violation between the constraint and the data action, the action is aborted by the constraint. It can be specified when the table is created (using CREATE TABLE) or after it is created (using ALTER TABLE).
### 1. NOT NULL
When a column is defined as NOT NULL, it becomes mandatory to enter a value in that column.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) NOT NULL
);
```
### 2. UNIQUE
Ensures that values in a column are unique.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) UNIQUE
);
```
### 3. CHECK
Specifies a condition that each row must satisfy.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) CHECK (logical_expression)
);
```
### 4. PRIMARY KEY
Used to uniquely identify each record in a table.
Properties:
Must contain unique values.
Cannot be null.
Should contain minimal fields.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size) PRIMARY KEY
);
```
### 5. FOREIGN KEY
Used to reference the primary key of another table.
Syntax:
```sql
CREATE TABLE Table_Name (
  column_name data_type(size),
  FOREIGN KEY (column_name) REFERENCES other_table(column)
);
```
### 6. DEFAULT
Used to insert a default value into a column if no value is specified.

Syntax:
```sql
CREATE TABLE Table_Name (
  col_name1 data_type,
  col_name2 data_type,
  col_name3 data_type DEFAULT 'default_value'
);
```

**Question 1**
--
<img width="733" height="322" alt="image" src="https://github.com/user-attachments/assets/9b5ed9a7-2560-440d-be80-e432e47ea0e4" />


```sql
INSERT INTO Student_details (RollNo, Name, Gender)
VALUES (204, 'Samuel Black', 'M')
```

**Output:**

<img width="825" height="202" alt="image" src="https://github.com/user-attachments/assets/9b0a10ae-3063-4968-a8c0-e8c68ca4c283" />


**Question 2**
---
<img width="927" height="232" alt="image" src="https://github.com/user-attachments/assets/843726c9-16b8-46f4-8b9c-20ac29e8b963" />


```sql
CREATE TABLE Shipments(
    ShipmentID INTEGER PRIMARY KEY,
    ShipmentDate DATE,
    SupplierID INTEGER,
    OrderID INTEGER,
    FOREIGN KEY (SupplierID) REFERENCES
Suppliers(SupplierID),
    Foreign Key (orderID) REFERENCES Orders(OrderID)
    );
```

**Output:**

<img width="1190" height="140" alt="image" src="https://github.com/user-attachments/assets/c1791784-a3e9-42bd-8fd7-962945ea997d" />


**Question 3**
---
<img width="670" height="250" alt="image" src="https://github.com/user-attachments/assets/89462e27-e38e-41e8-bf9e-346abd88373b" />


```sql
INSERT INTO Customers (CustomerID, Name, Address, Email)
SELECT CustomerID, Name, Address, Email
FROM old_customers;
```

**Output:**

<img width="1087" height="160" alt="image" src="https://github.com/user-attachments/assets/446d7df7-1a02-414c-a0a8-181eb52a2ac1" />


**Question 4**
---
<img width="858" height="405" alt="image" src="https://github.com/user-attachments/assets/fcc70efe-dd1e-4fe6-a942-228a6b75eedd" />


```sql
ALTER TABLE customer
ADD COLUMN discount DECIMAL(5,2);
```

**Output:**

<img width="1323" height="238" alt="image" src="https://github.com/user-attachments/assets/59bf54a5-c85e-4dfa-b86d-e5307fc8100e" />


**Question 5**
---
<img width="605" height="266" alt="image" src="https://github.com/user-attachments/assets/c27c4284-502b-4e7a-92a0-f8dc82ab6d89" />


```sql
INSERT INTO Employee (EmployeeID, Name, Position,Department, Salary)
VALUES
(2        ,   'John Smith' , 'Developer' ,  'IT'   ,       75000),
(3        ,   'Anna Bell'  , 'Designer'  ,  'Marketing' ,  68000);
```

**Output:**

<img width="1256" height="213" alt="image" src="https://github.com/user-attachments/assets/5650800c-62a6-46ab-9b05-071f8f0d5f65" />


**Question 6**
---
<img width="560" height="246" alt="image" src="https://github.com/user-attachments/assets/ec1add2c-13a8-42b2-91fe-47008bed5992" />


```sql
CREATE TABLE Products(
ProductID INTEGER PRIMARY KEY,
ProductName TEXT NOT NULL,
Price REAL CHECK (Price>0),
Stock INTEGER CHECK (STOCK >=0)
);
```

**Output:**

<img width="937" height="162" alt="image" src="https://github.com/user-attachments/assets/806f8655-f430-4d5b-bde7-e777e22283bd" />


**Question 7**
---
<img width="635" height="312" alt="image" src="https://github.com/user-attachments/assets/8dd1c1ee-2cb6-40f5-8191-1c7456d4f536" />


```sql
CREATE TABLE Employees(
EmployeeID INTEGER,
FirstName TEXT,
LastName TEXT,
HireDate DATE
);
```

**Output:**

<img width="1091" height="185" alt="image" src="https://github.com/user-attachments/assets/f6beebc9-392e-467c-bd5e-f0f8eb4fadd0" />


**Question 8**
---
<img width="691" height="245" alt="image" src="https://github.com/user-attachments/assets/8666f3c4-d53c-4b6b-97c1-e5ed12b5c363" />


```sql
CREATE TABLE Invoices(
 InvoiceID INTEGER PRIMARY KEY,
 InvoiceDate DATE ,
 DueDate DATE CHECK (dueDate > InvoiceDate),
 Amount REAL CHECK (Amount>0));
```

**Output:**

<img width="1003" height="162" alt="image" src="https://github.com/user-attachments/assets/e9ea2ccf-dbd0-484d-8e6f-ffa2ef49198f" />


**Question 9**
---
<img width="1157" height="278" alt="image" src="https://github.com/user-attachments/assets/8cc70e85-8ec6-4aa3-9e13-5807943061f6" />


```sql
CREATE TABLE Invoices(
 InvoiceID INTEGER PRIMARY KEY,
 InvoiceDate DATE,
 Amount REAL CHECK(Amount>0),
 DueDate DATE CHECK (DueDate > InvoiceDate),
 OrderID INTEGER,
 FOREIGN KEY (OrderID) REFERENCES Orders(OrderId)
 );
 
```

**Output:**

<img width="1300" height="190" alt="image" src="https://github.com/user-attachments/assets/e7ac4e2b-95fa-4d26-954b-a9fd29cb9591" />


**Question 10**
---
<img width="962" height="280" alt="image" src="https://github.com/user-attachments/assets/5fc46e0e-bbe5-4b65-ae5e-e9e325f5bfd2" />


```sql
ALTER TABLE Companies
RENAME COLUMN name TO first_name;

ALTER TABLE Companies
ADD COLUMN mobilenumb number;

ALTER TABLE Companies
ADD COLUMN DOB Date;

ALTER TABLE Companies
ADD COLUMN State varchar(30);
```

**Output:**

<img width="1282" height="256" alt="image" src="https://github.com/user-attachments/assets/d55304b3-4c42-4850-9fd0-658a8d258660" />



## RESULT
Thus, the SQL queries to implement different types of constraints and DDL commands have been executed successfully.
