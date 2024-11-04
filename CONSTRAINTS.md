CREATE TABLE Employee (
    emp_id INT PRIMARY KEY,
    ename VARCHAR(30) NOT NULL,
    job_desc VARCHAR(20) DEFAULT 'unassigned',
    salary INT,
    pan VARCHAR(10) UNIQUE
);

INSERT INTO Employee (emp_id, ename, job_desc, salary, pan) VALUES 
(1, 'Rajesh', 'Manager', 130000, 'ABCDE1234F'),
(2, 'Meera', 'Developer', 145000, 'FGHIJ5678K'),
(3, 'Vinay', 'Designer', 115000, 'KLMNO9876P');

SELECT * FROM Employee;

![image](https://github.com/user-attachments/assets/5b8969bf-733d-414f-8414-1ef577ebdee2)
