CREATE TABLE tasks (
    task_id INT PRIMARY KEY,
    task_name VARCHAR(50) NOT NULL,
    start_date DATE,
    end_date DATE
);

CREATE TABLE employees (
    emp_id INT PRIMARY KEY,
    emp_name VARCHAR(30) NOT NULL,
    job_title VARCHAR(20) DEFAULT 'unassigned',
    task_id INT,
    FOREIGN KEY (task_id) REFERENCES tasks(task_id)
);

INSERT INTO tasks (task_id, task_name, start_date, end_date) VALUES 
(1, 'Website Development', '2024-01-01', '2024-06-30'), 
(2, 'Budget Management', '2024-02-15', '2024-08-15');

INSERT INTO employees (emp_id, emp_name, job_title, task_id) VALUES 
(1, 'Vishak', 'Developer', 1), 
(2, 'Thamem', 'Manager', 2);

SELECT * FROM tasks;
SELECT * FROM employees;
![image](https://github.com/user-attachments/assets/9b5f79a1-81d5-42da-95b9-78645b93936d)
![image](https://github.com/user-attachments/assets/1997554c-dda2-4122-83f7-7e869c073106)

