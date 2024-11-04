CREATE TABLE DeptInfo (
    dept_id INT PRIMARY KEY,
    dept_name VARCHAR(50)
);

INSERT INTO DeptInfo (dept_id, dept_name) VALUES 
(1, 'Sales'),
(2, 'Research'),
(3, 'HR'),
(4, 'Finance'),
(5, 'Marketing'),
(6, 'Logistics');

SELECT * FROM DeptInfo;
SELECT DISTINCT dept_name FROM DeptInfo;
SELECT * FROM DeptInfo ORDER BY dept_name ASC;

![image](https://github.com/user-attachments/assets/f4dda76a-3306-44e8-9160-cb69f0037e52)

![image](https://github.com/user-attachments/assets/26570b6e-e337-4f71-81cf-4619ada870bd)

![image](https://github.com/user-attachments/assets/ce50c7ad-91d8-4871-af36-109a33e2bcff)

