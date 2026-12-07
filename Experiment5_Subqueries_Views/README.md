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
<img width="1115" height="551" alt="image" src="https://github.com/user-attachments/assets/4e02d977-1d61-42eb-9fac-9c8868b7dba2" />


```sql
SELECT name, city
FROM customer
WHERE city IN (
  SELECT city
  FROM customer
  WHERE id IN (3, 7)
);
```

**Output:**

<img width="801" height="539" alt="image" src="https://github.com/user-attachments/assets/d02bd971-3b89-4c72-97ae-d54adeef8c03" />


**Question 2**
---

<img width="1244" height="671" alt="image" src="https://github.com/user-attachments/assets/463c481b-4749-42c9-b341-850896d7558d" />

```sql
SELECT student_name, grade
FROM GRADES g
WHERE grade = (
  SELECT MIN(grade)
  FROM GRADES
  WHERE subject = g.subject
);
```

**Output:**


<img width="821" height="520" alt="image" src="https://github.com/user-attachments/assets/6c2c5a84-b455-4dcc-91e4-ca911fed9c1a" />

**Question 3**
---

<img width="1114" height="555" alt="image" src="https://github.com/user-attachments/assets/37059221-7ff1-4520-b713-3b51c7b1e6ad" />


```sql
SELECT name
FROM customer
WHERE phone IN (
  SELECT phone
  FROM customer
  GROUP BY phone
  HAVING COUNT(*) = 1
);
```

**Output:**


<img width="625" height="555" alt="image" src="https://github.com/user-attachments/assets/e329162d-b410-45a0-b12d-4d7036579f88" />


**Question 4**
---

<img width="1034" height="740" alt="image" src="https://github.com/user-attachments/assets/d26bcc9c-5479-417d-a6e0-05cb6ea77249" />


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

<img width="1270" height="427" alt="image" src="https://github.com/user-attachments/assets/8da13445-aee7-45c3-b5f2-972d2f09b07f" />


**Question 5**
---

<img width="939" height="516" alt="image" src="https://github.com/user-attachments/assets/50777355-6443-476f-901d-2d74287b4f27" />


```sql
SELECT medication_id, medication_name, dosage
FROM Medications
WHERE dosage = (
  SELECT MIN(dosage)
  FROM Medications
);
```

**Output:**


<img width="916" height="484" alt="image" src="https://github.com/user-attachments/assets/6427ec2e-9af7-4c6d-ac20-1c2a5a332629" />


**Question 6**
---

<img width="1174" height="654" alt="image" src="https://github.com/user-attachments/assets/f6ffeb01-80a0-4220-90d4-3293dd04fa10" />


```sql
SELECT *
FROM Employee
WHERE age < (
  SELECT AVG(age)
  FROM Employee
  WHERE income > 250000
);
```

**Output:**


<img width="1244" height="584" alt="image" src="https://github.com/user-attachments/assets/6074fefc-16cf-48c5-8ba1-ea5a2371e6b7" />


**Question 7**
---

<img width="1193" height="643" alt="image" src="https://github.com/user-attachments/assets/d044733d-df18-414e-a53b-09df4e6c3581" />


```sql
SELECT *
FROM Employee
WHERE age < (
  SELECT AVG(age)
  FROM Employee
  WHERE income > 1000000
);
```

**Output:**

<img width="1283" height="552" alt="image" src="https://github.com/user-attachments/assets/e24bcdcb-3d90-4c22-be48-0050058412fd" />


**Question 8**
---

<img width="1024" height="750" alt="image" src="https://github.com/user-attachments/assets/213934ca-ee10-4caf-acd1-ccae403371a0" />


```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY > 1500;
```

**Output:**


<img width="1252" height="698" alt="image" src="https://github.com/user-attachments/assets/d2230d36-a790-4a1e-a01f-5e2d9709490b" />


**Question 9**
---
<img width="933" height="469" alt="image" src="https://github.com/user-attachments/assets/7770eed0-61a4-4267-84b5-d882a744a308" />


```sql
SELECT *
FROM Departments
WHERE LENGTH(department_name) > (
  SELECT AVG(LENGTH(department_name))
  FROM Departments
);
```

**Output:**

<img width="727" height="538" alt="image" src="https://github.com/user-attachments/assets/4a81c6d3-5bc8-4269-9225-b9342b1c6074" />


**Question 10**
---

<img width="991" height="665" alt="image" src="https://github.com/user-attachments/assets/076a73ed-5b66-4fbd-8a13-69863a267bae" />



```sql
SELECT *
FROM CUSTOMERS
WHERE SALARY < 2500;
```

**Output:**
<img width="1276" height="552" alt="image" src="https://github.com/user-attachments/assets/13745657-44c0-4f4f-8caa-7bc8d6a31c6b" />



## RESULT
Thus, the SQL queries to implement subqueries and views have been executed successfully.
