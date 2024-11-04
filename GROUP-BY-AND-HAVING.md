CREATE TABLE SalesRecords (
    sale_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    sale_amount DECIMAL(10, 2),
    sale_date DATE
);

INSERT INTO SalesRecords (sale_id, product_name, sale_amount, sale_date) VALUES 
(1, 'Computer', 1500.00, '2024-10-10'),
(2, 'iPhone', 1400.00, '2024-10-12'),
(3, 'Phone', 800.00, '2024-10-13'),
(4, 'Phone', 750.00, '2024-10-15'),
(5, 'Tablet', 300.00, '2024-10-15');
SELECT * FROM SalesRecords;

![image](https://github.com/user-attachments/assets/dcd32087-848b-4b87-a260-0b8c1f774bbd)

## GROUP BY
CREATE TABLE SalesRecords (
    sale_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    sale_amount DECIMAL(10, 2),
    sale_date DATE
);

INSERT INTO SalesRecords (sale_id, product_name, sale_amount, sale_date) VALUES 
(1, 'Computer', 1500.00, '2024-10-10'),
(2, 'iPhone', 1400.00, '2024-10-12'),
(3, 'Phone', 800.00, '2024-10-13'),
(4, 'Phone', 750.00, '2024-10-15'),
(5, 'Tablet', 300.00, '2024-10-15');
SELECT product_name, COUNT(*) AS total_sales 
FROM SalesRecords 
GROUP BY product_name;
![image](https://github.com/user-attachments/assets/f7002a1c-9e63-409e-9abd-a06b4898223f)

## HAVING
CREATE TABLE SalesRecords (
    sale_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    sale_amount DECIMAL(10, 2),
    sale_date DATE
);

INSERT INTO SalesRecords (sale_id, product_name, sale_amount, sale_date) VALUES 
(1, 'Computer', 1500.00, '2024-10-10'),
(2, 'iPhone', 1400.00, '2024-10-12'),
(3, 'Phone', 800.00, '2024-10-13'),
(4, 'Phone', 750.00, '2024-10-15'),
(5, 'Tablet', 300.00, '2024-10-15');
SELECT product_name, SUM(sale_amount) AS total_amount 
FROM SalesRecords 
GROUP BY product_name 
HAVING SUM(sale_amount) > 1000;
![image](https://github.com/user-attachments/assets/558312d3-aca6-42e8-97cb-7875cc9e814d)
