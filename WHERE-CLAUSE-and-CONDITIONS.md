CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    jobdesp VARCHAR(100),
    salary DECIMAL(10, 2)
);

-- Step 2: Insert new values into the employees table
INSERT INTO employees (id, name, jobdesp, salary) VALUES 
(1, 'Vishak', 'Software Engineer', 70000.00), 
(2, 'Charan', 'Data Analyst', 65000.00), 
(3, 'Jana', 'HR Manager', 60000.00), 
(4, 'Jai', 'Marketing Specialist', 55000.00), 
(5, 'Bhavan', 'Product Manager', 80000.00);
SELECT * FROM employees;
![image](https://github.com/user-attachments/assets/3679f61f-d4fb-42a9-baff-f991fb2c7db4)
## WHERE
SELECT * FROM employees WHERE salary > 60000;
![image](https://github.com/user-attachments/assets/55aadd3a-4286-429c-adf0-03796d61548b)
## AND
SELECT * FROM employees WHERE jobdesp = 'Software Engineer' AND salary > 65000;
![image](https://github.com/user-attachments/assets/0303529b-a0de-4bd1-8ea1-4f309e367b8d)
## OR
SELECT * FROM employees WHERE jobdesp = 'Data Analyst' OR jobdesp = 'HR Manager';
![image](https://github.com/user-attachments/assets/cf5a623d-d8b8-44e8-b4ea-e73c90982739)
## IN
SELECT * FROM employees WHERE name IN ('Vishak', 'Charan', 'Jai');
![image](https://github.com/user-attachments/assets/3dca0800-d398-40e0-959b-7cac2e19516c)
## NOT IN
SELECT * FROM employees WHERE jobdesp NOT IN ('Product Manager', 'HR Manager');
![image](https://github.com/user-attachments/assets/c4f99e60-ca78-4d11-a5cf-a3c1681aa744)
## LIKE
SELECT * FROM employees WHERE name LIKE 'D%';
![image](https://github.com/user-attachments/assets/b23b2235-4f8b-45c7-be4e-8ae3716ae96f)
## UPDATE
UPDATE employees SET salary = 75000.00 WHERE name = 'Vishak';
SELECT * FROM employees;
![image](https://github.com/user-attachments/assets/97057843-de5d-4231-b062-ba36fb9a986f)
