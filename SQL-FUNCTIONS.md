CREATE TABLE StudentData (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(50),
    department VARCHAR(50),
    age INT,
    marks INT
);

INSERT INTO StudentData (student_id, student_name, department, age, marks) VALUES 
(1, 'Riya', 'Mathematics', 20, 90),
(2, 'Arjun', 'Physics', 21, 88),
(3, 'Meera', 'Chemistry', 19, 85),
(4, 'Kiran', 'Biology', 22, 95),
(5, 'Sita', 'Mathematics', 20, 92);

SELECT * FROM StudentData;

![image](https://github.com/user-attachments/assets/da5c1a6a-a3b2-4fc0-9183-5a864087c1c9)

SELECT COUNT(*) AS student_count FROM StudentData;

![image](https://github.com/user-attachments/assets/ac10695b-07a2-43c6-905d-30178e187903)

SELECT SUM(marks) AS total_marks FROM StudentData;

![image](https://github.com/user-attachments/assets/21123e12-5888-4de6-a677-affb7c5670e2)

SELECT AVG(marks) AS average_marks FROM StudentData;

![image](https://github.com/user-attachments/assets/ec8c32e1-35a6-4faf-95bf-dea7c62d1bd4)

SELECT MAX(marks) AS highest_marks, MIN(marks) AS lowest_marks FROM StudentData;

![image](https://github.com/user-attachments/assets/641c7309-2792-4b78-a496-4459778bcab5)

SELECT UPPER(student_name) AS name_upper FROM StudentData;

![image](https://github.com/user-attachments/assets/df12d870-73c6-4a9e-bcea-f20e2da85a5d)

SELECT student_name || ' - ' || department AS name_department FROM StudentData;

![image](https://github.com/user-attachments/assets/479140cb-d319-476f-9050-422a5e80e673)

