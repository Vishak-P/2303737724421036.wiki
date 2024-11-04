CREATE TABLE ClassAttendance (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    attendance_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(10)
);

INSERT INTO ClassAttendance (student_id, student_name, status) VALUES (1, 'Alice', 'Present');
INSERT INTO ClassAttendance (student_id, student_name, status) VALUES (2, 'Bob', 'Absent');

SELECT * FROM ClassAttendance;

![image](https://github.com/user-attachments/assets/2b81a8cc-1778-482c-b886-47103f5fa3ff)

