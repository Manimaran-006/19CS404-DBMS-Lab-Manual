# Experiment 6: Joins

## AIM
To study and implement different types of joins.

## THEORY

SQL Joins are used to combine records from two or more tables based on a related column.

### 1. INNER JOIN
Returns records with matching values in both tables.

**Syntax:**
```sql
SELECT columns
FROM table1
INNER JOIN table2
ON table1.column = table2.column;
```

### 2. LEFT JOIN
Returns all records from the left table, and matched records from the right.

**Syntax:**

```sql
SELECT columns
FROM table1
LEFT JOIN table2
ON table1.column = table2.column;
```
### 3. RIGHT JOIN
Returns all records from the right table, and matched records from the left.

**Syntax:**

```sql
SELECT columns
FROM table1
RIGHT JOIN table2
ON table1.column = table2.column;
```
### 4. FULL OUTER JOIN
Returns all records when there is a match in either left or right table.

**Syntax:**

```sql
SELECT columns
FROM table1
FULL OUTER JOIN table2
ON table1.column = table2.column;
```

**Question 1**
--
<img width="1355" height="475" alt="image" src="https://github.com/user-attachments/assets/65df562c-ecb0-4431-85b7-06b07ae07529" />


```sql
SELECT p.date_of_birth,
       a.*
FROM patients AS p
INNER JOIN appointments AS a
ON p.patient_id = a.patient_id
WHERE p.first_name = 'Alice';
```

**Output:**

<img width="1198" height="255" alt="image" src="https://github.com/user-attachments/assets/62d4a2b4-6af1-4ef6-bd2b-4bdf95b99431" />


**Question 2**
---
<img width="1347" height="281" alt="image" src="https://github.com/user-attachments/assets/966b89cb-2ee9-4315-8f3a-7694fb2e5448" />


```sql
SELECT s.name,
       c.cust_name,
       c.city,
       c.grade,
       c.salesman_id
FROM salesman AS s
LEFT JOIN customer AS c
ON s.salesman_id = c.salesman_id
WHERE c.grade <= 100;
```

**Output:**

<img width="1137" height="357" alt="image" src="https://github.com/user-attachments/assets/865f2004-d839-4068-9390-44e645f02dd8" />


**Question 3**
---
<img width="960" height="647" alt="image" src="https://github.com/user-attachments/assets/6d953a72-53c5-49cd-b151-a6cf1624b233" />


```sql
SELECT o.ord_no,
       o.purch_amt,
       c.cust_name,
       c.city
FROM orders AS o
INNER JOIN customer AS c
ON o.customer_id = c.customer_id
WHERE o.purch_amt BETWEEN 500 AND 2000;
```

**Output:**

<img width="917" height="307" alt="image" src="https://github.com/user-attachments/assets/5fd855ed-73c7-4dea-a940-8a9bdb6f0146" />


**Question 4**
---
<img width="1351" height="1001" alt="image" src="https://github.com/user-attachments/assets/603dec1f-4d47-4064-a4ef-53be71cf87cf" />


```sql
SELECT
    c.cust_name,
    c.city,
    o.ord_no,
    o.ord_date,
    o.purch_amt AS "Order Amount",
    s.name,
    s.commission
FROM customer c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
LEFT JOIN salesman s
    ON c.salesman_id = s.salesman_id;
```

**Output:**
<img width="1370" height="827" alt="image" src="https://github.com/user-attachments/assets/f2d14dfc-688c-4bd0-b7b5-9b16eb4073e4" />


**Question 5**
---
<img width="1307" height="215" alt="image" src="https://github.com/user-attachments/assets/e3ab11ec-cbd1-4ad5-a3cf-8c5961045714" />


```sql
SELECT s.name
FROM salesman AS s
LEFT JOIN customer AS c
ON s.salesman_id = c.salesman_id
WHERE c.city = 'New York';
```

**Output:**

<img width="421" height="252" alt="image" src="https://github.com/user-attachments/assets/e0ac0624-7615-4706-bcbc-b929fac06dfd" />


**Question 6**
---
<img width="913" height="628" alt="image" src="https://github.com/user-attachments/assets/bdc8b143-d0a9-4677-85ed-e503f76a405b" />


```sql
SELECT
    c.cust_name AS "Customer Name",
    c.city,
    s.name AS Salesman,
    s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="922" height="602" alt="image" src="https://github.com/user-attachments/assets/08e14569-46b0-43db-a07f-76767229b170" />


**Question 7**
---
<img width="1346" height="472" alt="image" src="https://github.com/user-attachments/assets/371f6633-1264-4547-955f-5de597d03ae8" />


```sql
SELECT
    p.first_name AS patient_name
FROM patients p
INNER JOIN doctors d
ON p.doctor_id = d.doctor_id
WHERE d.first_name = 'Emily'
  AND d.last_name = 'Johnson'
  AND p.discharge_date IS NOT NULL;
```

**Output:**

<img width="332" height="257" alt="image" src="https://github.com/user-attachments/assets/91f61df8-5166-4940-8462-7a5aa80aab73" />


**Question 8**
---
<img width="1366" height="607" alt="image" src="https://github.com/user-attachments/assets/72235d49-6df2-41cb-b0d8-f1ee6156ad59" />


```sql
SELECT
    c.cust_name AS "Customer Name",
    c.city,
    s.name AS Salesman,
    s.city,
    s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
WHERE c.city <> s.city
AND s.commission > 0.12;
```

**Output:**
<img width="1075" height="407" alt="image" src="https://github.com/user-attachments/assets/7d6720cd-66c9-491a-8e3f-d05f72e149c7" />


**Question 9**
---
<img width="1163" height="531" alt="image" src="https://github.com/user-attachments/assets/96a59f76-faa4-42fe-8dea-0d19eacc6b6e" />


```sql
SELECT
    p.admission_date,
    s.surgery_date
FROM patients AS p
INNER JOIN surgeries AS s
ON p.patient_id = s.patient_id;

```

**Output:**

<img width="561" height="353" alt="image" src="https://github.com/user-attachments/assets/96933701-04fb-4aba-a94a-bf9c86f2fb09" />


**Question 10**
---
<img width="1065" height="657" alt="image" src="https://github.com/user-attachments/assets/95cae76b-103d-4c85-8186-d640497e8e9e" />


```sql
SELECT
    c.cust_name,
    c.city,
    c.grade,
    s.name AS Salesman,
    s.city
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id
ORDER BY c.customer_id ASC;
```

**Output:**
<img width="1060" height="606" alt="image" src="https://github.com/user-attachments/assets/ee9da3ae-d468-4d20-9cca-9ebe0ceca373" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
