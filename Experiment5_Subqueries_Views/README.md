# Experiment 5: Subqueries and Views

## AIM
To study and implement subqueries and views.

## THEORY

### Subqueries
A subquery is a query inside another SQL query and is embedded in:
- WHERE clause
- HAVING clause
- FROM clause

**Types:**
- **Single-row subquery**:
  Sub queries can also return more than one value. Such results should be made use along with the operators in and any.
- **Multiple-row subquery**:
  Here more than one subquery is used. These multiple sub queries are combined by means of ‘and’ & ‘or’ keywords.
- **Correlated subquery**:
  A subquery is evaluated once for the entire parent statement whereas a correlated Sub query is evaluated once per row processed by the parent statement.

**Example:**
```sql
SELECT * FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);
```
### Views
A view is a virtual table based on the result of an SQL SELECT query.
**Create View:**
```sql
CREATE VIEW view_name AS
SELECT column1, column2 FROM table_name WHERE condition;
```
**Drop View:**
```sql
DROP VIEW view_name;
```

**Question 1**
--
<img width="893" height="496" alt="image" src="https://github.com/user-attachments/assets/50bda93e-69d4-4d7e-b515-c6650fad26c8" />


```sql
SELECT s.salesman_id, s.name
FROM salesman s
JOIN customer c
ON s.salesman_id = c.salesman_id
GROUP BY s.salesman_id, s.name
HAVING COUNT(c.customer_id) > 1;
```

**Output:**

<img width="401" height="310" alt="image" src="https://github.com/user-attachments/assets/deb29dd2-147b-43cf-a97b-2298d4bc404c" />


**Question 2**
---
<img width="1110" height="392" alt="image" src="https://github.com/user-attachments/assets/09287e0b-43a0-4bea-bef3-76a44f117163" />


```sql
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE purch_amt > (
    SELECT AVG(purch_amt)
    FROM orders
    WHERE ord_date = '2012-10-10'
);
```

**Output:**

<img width="873" height="298" alt="image" src="https://github.com/user-attachments/assets/b3d9c089-187b-4f47-877d-2c2129b47745" />


**Question 3**
---
<img width="707" height="370" alt="image" src="https://github.com/user-attachments/assets/4611a36f-ef58-43d7-a45f-f078995505f6" />


```sql
SELECT id, name, city, email, phone
FROM customer
WHERE city <> (
    SELECT city
    FROM customer
    ORDER BY id DESC
    LIMIT 1
);
```

**Output:**

<img width="940" height="297" alt="image" src="https://github.com/user-attachments/assets/fd44ffa6-8d12-4581-886f-29196be138ea" />


**Question 4**
---
<img width="815" height="423" alt="image" src="https://github.com/user-attachments/assets/59ac0505-e968-429d-a9ee-4eb022db08f9" />


```sql
SELECT *
FROM CUSTOMERS
WHERE ADDRESS = 'Delhi'
AND AGE < 30
ORDER BY ID ASC;
```

**Output:**

<img width="900" height="236" alt="image" src="https://github.com/user-attachments/assets/4d30a74f-4ded-48ab-9c22-0f532cc8197a" />


**Question 5**
---
<img width="1162" height="370" alt="image" src="https://github.com/user-attachments/assets/2f2377ce-8060-4955-981e-3d07ccdd7d24" />


```sql
SELECT ord_no, purch_amt, ord_date, customer_id, salesman_id
FROM orders
WHERE salesman_id IN (
    SELECT salesman_id
    FROM orders
    WHERE customer_id = 3007
);
```

**Output:**

<img width="847" height="281" alt="image" src="https://github.com/user-attachments/assets/3f7feeef-4a75-4032-89b1-6238279b71e6" />

**Question 6**
---
<img width="775" height="455" alt="image" src="https://github.com/user-attachments/assets/c935b852-387a-4634-9359-d5a5d9b9ea99" />


```sql
SELECT commission
FROM salesman
WHERE salesman_id IN (
    SELECT salesman_id
    FROM customer
    WHERE city = 'Paris'
);
```

**Output:**

<img width="266" height="215" alt="image" src="https://github.com/user-attachments/assets/37ebbe43-b1f9-4c55-b650-6634b35e1f37" />


**Question 7**
---
<img width="703" height="500" alt="image" src="https://github.com/user-attachments/assets/f9a540b4-6c4a-4628-84ac-aedb879fbdf9" />


```sql
SELECT *
FROM customer
WHERE customer_id = (
    SELECT salesman_id - 2001
    FROM salesman
    WHERE name = 'Mc Lyon'
);
```

**Output:**

<img width="887" height="193" alt="image" src="https://github.com/user-attachments/assets/f78596c9-799f-423e-8535-19094e6d7860" />


**Question 8**
---
<img width="646" height="503" alt="image" src="https://github.com/user-attachments/assets/f59af644-0968-48c0-afa7-2a697f5d5566" />


```sql
SELECT *
FROM CUSTOMERS
WHERE AGE < 30;
```

**Output:**

<img width="865" height="368" alt="image" src="https://github.com/user-attachments/assets/73a70e3a-30cb-4fdd-84f5-c219cf1abaef" />


**Question 9**
---
<img width="673" height="410" alt="image" src="https://github.com/user-attachments/assets/6b1a99a7-6549-401d-b16c-f1bc30bb2301" />


```sql
SELECT *
FROM CUSTOMERS
WHERE ADDRESS = 'Delhi';
```

**Output:**
<img width="825" height="215" alt="image" src="https://github.com/user-attachments/assets/d1f68620-16cb-4035-b126-667f3adc09ee" />


**Question 10**
---
<img width="688" height="412" alt="image" src="https://github.com/user-attachments/assets/0edc91b2-cade-4475-b526-3354f227ea28" />


```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY = 1500;
```

**Output:**

<img width="842" height="212" alt="image" src="https://github.com/user-attachments/assets/5cea5621-c0e7-4ebf-8d41-2d241a9a65d8" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
