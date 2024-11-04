CREATE TABLE residence (
    id INT,
    name VARCHAR(50),
    city VARCHAR(50),
    status VARCHAR(10)
);

INSERT INTO residence (id, name, city, status) VALUES 
(1, 'Vishak', 'San Francisco', 'active'), 
(2, 'Deepak', 'Seattle', 'inactive'), 
(3, 'Jana', 'Austin', 'active');


SELECT * FROM residence;

![image](https://github.com/user-attachments/assets/e438f486-626e-472b-9a87-020e06cb402e)


CREATE VIEW active_residence_view AS 
SELECT id, name, city FROM residence WHERE status = 'active';
SELECT * FROM active_residence_view;

![image](https://github.com/user-attachments/assets/612a9bc1-34ff-4699-96c7-67b80e614818)
