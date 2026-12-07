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
<img width="762" height="830" alt="image" src="https://github.com/user-attachments/assets/2af6dd5e-6492-456e-8b61-8b6a0479344e" />


```sql
SELECT
    o.ord_no,
    o.ord_date,
    o.purch_amt,
    c.cust_name AS "Customer Name",
    c.grade,
    s.name AS "Salesman",
    s.commission
FROM orders o
INNER JOIN customer c
    ON o.customer_id = c.customer_id
INNER JOIN salesman s
    ON o.salesman_id = s.salesman_id;
```

**Output:**

<img width="1419" height="824" alt="image" src="https://github.com/user-attachments/assets/245b26a7-a1a7-42c4-b348-344f033ac1e4" />


**Question 2**
---

<img width="1323" height="444" alt="image" src="https://github.com/user-attachments/assets/5897766b-06a2-4991-b94b-7c63932de02b" />

```sql
SELECT
    c.cust_name,
    o.ord_no,
    o.ord_date,
    o.purch_amt
FROM customer c
LEFT JOIN orders o
ON c.customer_id = o.customer_id;
```

**Output:**

<img width="977" height="821" alt="image" src="https://github.com/user-attachments/assets/ce9e39a1-3882-4875-98f8-66f3b7c89b02" />


**Question 3**
---
<img width="1420" height="573" alt="image" src="https://github.com/user-attachments/assets/b97b205c-e89a-455c-a85e-b804ab2a46d7" />


```sql
SELECT c.cust_name
FROM customer c
LEFT JOIN orders o
ON c.customer_id = o.customer_id;

```

**Output:**

<img width="625" height="877" alt="image" src="https://github.com/user-attachments/assets/2d441cb0-8f93-4dc4-8eb1-71b3985cc8ea" />


**Question 4**
---
<img width="1233" height="706" alt="image" src="https://github.com/user-attachments/assets/59655c69-5cd8-40a7-aeeb-2e022075b9b7" />


```sql
SELECT t.*
FROM test_results t
INNER JOIN patients p
ON t.patient_id = p.patient_id
WHERE p.first_name = 'Alice';
```

**Output:**

<img width="1276" height="518" alt="image" src="https://github.com/user-attachments/assets/ef14df3b-9984-43af-ab16-d97698a9d201" />


**Question 5**
---
<img width="1223" height="792" alt="image" src="https://github.com/user-attachments/assets/e1a17906-f2b3-407c-af03-7e3f4f7fa6dd" />

```sql
SELECT
    o.ord_no,
    o.purch_amt,
    c.cust_name,
    c.city
FROM orders o
INNER JOIN customer c
ON o.customer_id = c.customer_id
WHERE o.purch_amt BETWEEN 500 AND 2000;
```

**Output:**

<img width="1264" height="550" alt="image" src="https://github.com/user-attachments/assets/52f5db87-19a1-4f8b-9173-f3c6b186c1d4" />


**Question 6**
---
<img width="1244" height="408" alt="image" src="https://github.com/user-attachments/assets/9a0f8182-c47b-48b8-924c-021a59e7540a" />


```sql
select c.*
from customer c
left join salesman s
  on s.salesman_id = c.salesman_id
where s.name = 'Mc Lyon';
```

**Output:**
<img width="1271" height="523" alt="image" src="https://github.com/user-attachments/assets/b34ac1b4-001e-4d65-bd02-444f5860756a" />



**Question 7**
---
<img width="1131" height="801" alt="image" src="https://github.com/user-attachments/assets/46f54908-840b-402c-9d69-7f17ac2c485d" />


```sql
SELECT
    c.cust_name AS "Customer Name",
    c.city,
    s.name AS "Salesman",
    s.commission
FROM customer c
INNER JOIN salesman s
ON c.salesman_id = s.salesman_id;
```

**Output:**

<img width="1200" height="790" alt="image" src="https://github.com/user-attachments/assets/49e92f95-37f9-42bc-ae43-e90179e3d6bc" />


**Question 8**
---
<img width="1220" height="799" alt="image" src="https://github.com/user-attachments/assets/dce272e7-66ee-43d4-a025-3802cd4e92b6" />


```sql
SELECT
    p.*,
    d.first_name AS doctor_name
FROM patients p
INNER JOIN doctors d
ON p.doctor_id = d.doctor_id;
```

**Output:**

<img width="1249" height="671" alt="image" src="https://github.com/user-attachments/assets/bb8488a0-60ed-4283-ac2a-42ed767af33e" />


**Question 9**
---
<img width="1271" height="757" alt="image" src="https://github.com/user-attachments/assets/bea10812-e92e-43a3-836b-520e77040fff" />


```sql
SELECT
    p.first_name AS patient_name,
    a.*
FROM patients p
INNER JOIN appointments a
ON p.patient_id = a.patient_id;
```

**Output:**

<img width="1264" height="633" alt="image" src="https://github.com/user-attachments/assets/d0dba6ee-5dfb-4b44-a02c-02a997ba49cb" />


**Question 10**
---
<img width="1065" height="679" alt="image" src="https://github.com/user-attachments/assets/d37e0928-d39b-486d-b281-5b17c9221c7c" />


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

<img width="1416" height="826" alt="image" src="https://github.com/user-attachments/assets/984fb86e-6411-4e8a-a8df-67bea3af140f" />



## RESULT
Thus, the SQL queries to implement different types of joins have been executed successfully.
