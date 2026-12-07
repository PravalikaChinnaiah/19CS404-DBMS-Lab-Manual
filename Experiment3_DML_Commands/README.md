# Experiment 3: DML Commands

## AIM
To study and implement DML (Data Manipulation Language) commands.

## THEORY

### 1. INSERT INTO
Used to add records into a relation.
These are three type of INSERT INTO queries which are as
A)Inserting a single record
**Syntax (Single Row):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES (value_1, value_2, ...);
```
**Syntax (Multiple Rows):**
```sql
INSERT INTO table_name (field_1, field_2, ...) VALUES
(value_1, value_2, ...),
(value_3, value_4, ...);
```
**Syntax (Insert from another table):**
```sql
INSERT INTO table_name SELECT * FROM other_table WHERE condition;
```
### 2. UPDATE
Used to modify records in a relation.
Syntax:
```sql
UPDATE table_name SET column1 = value1, column2 = value2 WHERE condition;
```
### 3. DELETE
Used to delete records from a relation.
**Syntax (All rows):**
```sql
DELETE FROM table_name;
```
**Syntax (Specific condition):**
```sql
DELETE FROM table_name WHERE condition;
```
### 4. SELECT
Used to retrieve records from a table.
**Syntax:**
```sql
SELECT column1, column2 FROM table_name WHERE condition;
```
**Question 1**

<img width="1018" height="589" alt="image" src="https://github.com/user-attachments/assets/1ae128ad-a61c-4c4c-a9fd-243efdac3437" />

SELECT Frequency, COUNT(*) AS TotalPrescriptions
FROM Prescriptions
GROUP BY Frequency;

**Output:**


<img width="947" height="625" alt="image" src="https://github.com/user-attachments/assets/a7f02306-7994-44d0-8d4d-5fd5abd94a8a" />


**Question 2**

<img width="1055" height="477" alt="image" src="https://github.com/user-attachments/assets/e0c40c79-b457-4c2a-8ac1-bff4bcc01180" />

SELECT Address, COUNT(*) AS TotalPatients
from Patients
GROUP BY Address;

**Output:**

<img width="679" height="495" alt="image" src="https://github.com/user-attachments/assets/c1ff4056-f601-4a21-b8ac-f248089e192a" />


**Question 3**

<img width="711" height="591" alt="image" src="https://github.com/user-attachments/assets/412a7d67-6b5a-4168-adf1-6dc7eea1f66c" />

SELECT PatientID, COUNT(*) AS TotalAppointments
from Appointments
Group by PatientID;

**Output:**

<img width="848" height="692" alt="image" src="https://github.com/user-attachments/assets/2d0e6763-22ba-4376-90eb-3db2f8ed2551" />

**Question 4**

<img width="742" height="507" alt="image" src="https://github.com/user-attachments/assets/930cca4a-780f-44b1-9d13-f175e05ce725" />

SELECT COUNT(*) AS employees_in_california
from employee
WHERE city='California';

**Output:**

<img width="631" height="398" alt="image" src="https://github.com/user-attachments/assets/da08839f-2c4f-407c-a333-0f38bf9b3ddc" />

**Question 5**

<img width="1011" height="504" alt="image" src="https://github.com/user-attachments/assets/d70cb7df-618d-4e41-8e00-394ada694fe9" />

SELECT COUNT(*) AS COUNT
FROM customer
WHERE grade IS NOT NULL;

**Output:**

<img width="484" height="410" alt="image" src="https://github.com/user-attachments/assets/92127b16-8425-42cb-bfc9-2e03878285de" />


**Question 6**

<img width="907" height="477" alt="image" src="https://github.com/user-attachments/assets/55805a29-794f-45dd-8079-274fffc78a6c" />

SELECT COUNT(*) AS employees_count
FROM employee
WHERE income>50000

**Output:**

<img width="543" height="414" alt="image" src="https://github.com/user-attachments/assets/a8f3780b-1d5e-496d-badd-24d51bd59ae9" />

**Question 7**

<img width="1032" height="504" alt="image" src="https://github.com/user-attachments/assets/1d0ef0bf-7acf-4fed-8524-c7ec2272a7bb" />

SELECT COUNT(*) AS COUNT
FROM customer
WHERE city='Noida';

**Output:**

<img width="448" height="397" alt="image" src="https://github.com/user-attachments/assets/5f50e153-8379-422d-8c69-51ace8aa72dc" />


**Question 8**

<img width="1182" height="522" alt="image" src="https://github.com/user-attachments/assets/e17bb36f-960c-485d-a2c3-e1049ec80961" />

SELECT occupation,AVG(workhour)
FROM employee1
GROUP BY occupation
Having Avg(workhour)BETWEEN 10 and 12

**Output:**

<img width="709" height="438" alt="image" src="https://github.com/user-attachments/assets/b7b7009e-608a-493f-9188-a1fc52b7b0ae" />


**Question 9**

<img width="1161" height="493" alt="image" src="https://github.com/user-attachments/assets/7c8b4868-fa48-4b1d-80ae-812592f612a6" />

SELECT category_id,MIN(price)AS Price
FROM products
GROUP BY category_id
HAVING MIN(Price)<10

**Output:**

<img width="631" height="453" alt="image" src="https://github.com/user-attachments/assets/fa9a4ed0-cc79-492d-9b72-caa37a198674" />

**Question 10**

<img width="881" height="586" alt="image" src="https://github.com/user-attachments/assets/dde120ab-ad1e-4353-91e6-10fde3efd279" />

SELECT address,AVG(salary)
FROM customer1
GROUP BY address
HAVING AVG(salary)<15000

**Output:**

<img width="679" height="629" alt="image" src="https://github.com/user-attachments/assets/5ae2d5c8-f38e-4934-b65b-4f45100db004" />




## RESULT
Thus, the SQL queries to implement DML commands have been executed successfully.
