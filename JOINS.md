CREATE TABLE Departments (
    DeptID INT PRIMARY KEY,
    DeptName VARCHAR(50)
);

CREATE TABLE Staff (
    EmpID INT PRIMARY KEY,
    Name VARCHAR(50),
    DeptID INT,
    FOREIGN KEY (DeptID) REFERENCES Departments(DeptID)
);

INSERT INTO Departments (DeptID, DeptName) VALUES 
(1, 'HR'), 
(2, 'Engineering'), 
(3, 'Marketing');

INSERT INTO Staff (EmpID, Name, DeptID) VALUES 
(1, 'Vishak', 1), 
(2, 'Vishnu', 2), 
(3, 'Jai', NULL), 
(4, 'Abi', 1);
SELECT * FROM Staff;
SELECT * FROM Departments;
![image](https://github.com/user-attachments/assets/1dbf05ec-33eb-4445-9d93-b590d33e7f36)
![image](https://github.com/user-attachments/assets/624aaf15-2b11-4492-a2d3-40c590a59aeb)

## INNER JOIN

SELECT Staff.Name AS Employee, Departments.DeptName AS Department 
FROM Staff 
INNER JOIN Departments ON Staff.DeptID = Departments.DeptID;
![image](https://github.com/user-attachments/assets/4be56a68-a56a-45ea-9736-9ece6b655159)

## LEFT JOIN

SELECT Staff.Name AS Employee, Departments.DeptName AS Department 
FROM Staff 
LEFT JOIN Departments ON Staff.DeptID = Departments.DeptID;

![image](https://github.com/user-attachments/assets/ffb167bc-9ea6-486c-b1fc-6995874291ea)

## RIGHT JOIN

SELECT Staff.Name AS Employee, Departments.DeptName AS Department 
FROM Staff 
RIGHT JOIN Departments ON Staff.DeptID = Departments.DeptID;
![image](https://github.com/user-attachments/assets/c2ca63dc-e247-43b0-8db8-202412bea6fa)

