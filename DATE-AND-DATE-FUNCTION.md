CREATE TABLE CourseAttendance (
    student_id INT PRIMARY KEY,
    student_name VARCHAR(100),
    attendance_date DATE DEFAULT CURRENT_DATE,
    status VARCHAR(10)
);

INSERT INTO CourseAttendance (student_id, student_name, status) VALUES 
(1, 'Riya', 'Present'),
(2, 'Arjun', 'Absent');

SELECT * FROM CourseAttendance;

![image](https://github.com/user-attachments/assets/18ccce60-8c79-4117-a1de-a6a65f561b41)
