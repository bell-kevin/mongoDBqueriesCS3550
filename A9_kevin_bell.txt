// Query 1: List all the orders in the northwind database.
Northwind2.orders.find({})

// Query 2: List all the orders placed by the customer with customer id: VINET
Northwind2.orders.find({"CustomerID": "VINET"})

// Query 3: List all the orders served by the employee with the last name "Buchanan".
Northwind2.orders.find({"Employee.LastName": "Buchanan"})

// Query 4: List all the orders either served by the employee with the last name "Buchanan" or served by the shipper "Federal Shipping".
Northwind2.orders.find({$or: [{"Employee.LastName": "Buchanan"}, {"Shipper.CompanyName": "Federal Shipping"}]})

// Query 5: List customer id and company name for orders that were shipped by "Federal Shipping".
Northwind2.orders.find({"Shipper.CompanyName": "Federal Shipping"}, {"CustomerID": 1, "Customer.CompanyName": 1})

// Query 6: List ObjectID of order, order-date, required-date, shipping date and shipper name for all the orders that are placed in 1997 or after.
Northwind2.orders.find({"OrderDate": {$gte: new Date('1997-01-01')}}, {"_id": 1, "OrderDate": 1, "RequiredDate": 1, "ShippedDate": 1, "Shipper.CompanyName": 1})

// Query 7: List customer id and company name of all the customers who ordered the product with the product name "Louisiana Fiery Hot Pepper Sauce".
Northwind2.orders.find({"OrderDetails.Product.ProductName": "Louisiana Fiery Hot Pepper Sauce"}, {"CustomerID": 1, "Customer.CompanyName": 1})

// Query 8: List CustomerID and Company Name of customer for all the orders with freight value greater than 50.
Northwind2.orders.find({"Freight": {$gt: 50}}, {"CustomerID": 1, "Customer.CompanyName": 1})

// Query 9: Equivalent mongo query for the given SQL query.
Northwind2.orders.aggregate([
    {$lookup: {from: "orderdetails", localField: "OrderID", foreignField: "OrderID", as: "orderdetails"}},
    {$unwind: "$orderdetails"},
    {$lookup: {from: "products", localField: "orderdetails.ProductID", foreignField: "ProductID", as: "product"}},
    {$unwind: "$product"},
    {$match: {"product.ProductName": "Chang"}}
])

// Query 10: Equivalent mongo query for the given SQL query.
Northwind2.orders.aggregate([
    {$lookup: {from: "orderdetails", localField: "OrderID", foreignField: "OrderID", as: "orderdetails"}},
    {$unwind: "$orderdetails"},
    {$lookup: {from: "products", localField: "orderdetails.ProductID", foreignField: "ProductID", as: "product"}},
    {$unwind: "$product"},
    {$lookup: {from: "shippers", localField: "ShipVia", foreignField: "ShipperID", as: "shipper"}},
    {$unwind: "$shipper"},
    {$match: {$or: [{"product.ProductName": "Chang"}, {"shipper.CompanyName": "Federal Shipping"}]}}
])
