1️⃣ Question:

Display all customers in the system.

SELECT * FROM Customer;

2️⃣ Question:

Display all restaurants.

SELECT * FROM Restaurant;

3️⃣ Question:

Display all orders with status 'Delivered'.

SELECT *
FROM Orders
WHERE Status = 'Delivered';

4️⃣ Question:

Find menu items with price greater than 500.

SELECT *
FROM Menu_Item
WHERE Price > 500;

5️⃣ Question:

Display customer name and their order ID.

SELECT C.Name, O.Order_ID
FROM Customer C
JOIN Orders O
ON C.Customer_ID = O.Customer_ID;

6️⃣ Question:

Display order ID and restaurant name.

SELECT O.Order_ID, R.Name AS Restaurant_Name
FROM Orders O
JOIN Restaurant R
ON O.Restaurant_ID = R.Restaurant_ID;

7️⃣ Question:

Display order ID and delivery person name.

SELECT O.Order_ID, D.Name AS Delivery_Person
FROM Orders O
JOIN Delivery_Person D
ON O.Delivery_ID = D.Delivery_ID;

8️⃣ Question:

Display customer name, restaurant name, and order date.

SELECT C.Name, R.Name AS Restaurant_Name, O.Order_Date
FROM Orders O
JOIN Customer C ON O.Customer_ID = C.Customer_ID
JOIN Restaurant R ON O.Restaurant_ID = R.Restaurant_ID;

9️⃣ Question:

Find total number of orders.

SELECT COUNT(Order_ID) AS Total_Orders
FROM Orders;

🔟 Question:

Calculate total revenue generated.

SELECT SUM(Total_Amount) AS Total_Revenue
FROM Orders;
1️⃣1️⃣ Question:


Find average order value.

SELECT AVG(Total_Amount) AS Average_Order_Value
FROM Orders;

12. Show Menu Items Above ₹200

SQL Query:

SELECT Item_Name, Price
FROM Menu_Item
WHERE Price > 200;

13. Show Orders Placed After 1st Jan 2024

SQL Query:

SELECT Order_ID, Order_Date
FROM Orders
WHERE Order_Date > '2024-01-01';

14. Find Delivery Person by Vehicle Number


SELECT *
FROM Delivery_Person
WHERE Vehicle_No = 'MH12AB1234';

15. Count of Items Per Restaurant


SELECT Restaurant_ID, COUNT(*) AS Total_Items
FROM Menu_Item
GROUP BY Restaurant_ID;

16.Find customers who have the same phone number.

SELECT C1.Name AS Customer1, 
       C2.Name AS Customer2, 
       C1.Phone
FROM Customer C1
JOIN Customer C2
ON C1.Phone = C2.Phone
AND C1.Customer_ID < C2.Customer_ID;

17.📌 Question:

Find restaurants located in the same area.

SELECT R1.Name AS Restaurant1,
       R2.Name AS Restaurant2,
       R1.Location
FROM Restaurant R1
JOIN Restaurant R2
ON R1.Location = R2.Location
AND R1.Restaurant_ID < R2.Restaurant_ID;

18.📌 Question:

Find orders that were placed on the same date.

SELECT O1.Order_ID AS Order1,
       O2.Order_ID AS Order2,
       O1.Order_Date
FROM Orders O1
JOIN Orders O2
ON O1.Order_Date = O2.Order_Date
AND O1.Order_ID < O2.Order_ID;

19. Show menu items sorted by price (low to high)

SELECT Item_Name, Price
FROM Menu_Item
ORDER BY Price ASC;

 20. Find the highest order amount

SELECT MAX(Total_Amount) AS Highest_Order_Amount
FROM Orders;

21 Find the average order value

SELECT AVG(Total_Amount) AS Average_Order_Value
FROM Orders;

22. Display restaurant name along with its menu items

SELECT R.Name AS Restaurant_Name,
       M.Item_Name,
       M.Price
FROM Restaurant R
JOIN Menu_Item M
ON R.Restaurant_ID = M.Restaurant_ID;

 23. Find the customer who placed the highest number of orders

SELECT C.Name, COUNT(O.Order_ID) AS Total_Orders
FROM Customer C
JOIN Orders O
ON C.Customer_ID = O.Customer_ID
GROUP BY C.Name
ORDER BY Total_Orders DESC
LIMIT 1;

24. Show top 5 highest priced menu items


SELECT Item_Name, Price
FROM Menu_Item
ORDER BY Price DESC
LIMIT 5;

 25. Find customers who have placed more than 3 orders


SELECT Customer_ID, COUNT(Order_ID) AS Total_Orders
FROM Orders
GROUP BY Customer_ID
HAVING COUNT(Order_ID) > 3;
