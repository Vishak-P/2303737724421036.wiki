CREATE TABLE properties (
    id INT,
    name VARCHAR(50),
    city VARCHAR(50),
    owner_name VARCHAR(50)
);

INSERT INTO properties (id, name, city, owner_name) VALUES 
(1, 'Alice', 'New York', 'Jana'),
(2, 'Bob', 'Los Angeles', 'Jai'),
(3, 'Charlie', 'Chicago', 'Sri');

CREATE TABLE orders (
    order_id INT,
    home_id INT,
    amount DECIMAL(10, 2)
);

INSERT INTO orders (order_id, home_id, amount) VALUES 
(1, 1, 1200),  
(2, 1, 800),  
(3, 2, 500),   
(4, 3, 300);  
## ALL
SELECT name 
FROM properties 
WHERE id = ALL (SELECT home_id FROM orders WHERE amount > 700);
![image](https://github.com/user-attachments/assets/e9aaa033-eba2-4e2a-9a3c-bdf2e39a21c6)
## ANY
SELECT name 
FROM properties 
WHERE id = ANY (SELECT home_id FROM orders WHERE amount > 500);
![image](https://github.com/user-attachments/assets/f2119642-bd8a-4315-ac9c-52462f9fc7f3)
## EXISTS
SELECT name 
FROM properties 
WHERE EXISTS (SELECT 1 FROM orders WHERE properties.id = orders.home_id);
![image](https://github.com/user-attachments/assets/686c652e-979d-48ed-b12e-b89938087d47)

