<a name="readme-top"></a>

# Assignment 9 - Basic Mongo Queries

All the necessary mongo db tools like restore, backup, export, import, etc. are found here. 

https://www.mongodb.com/try/download/database-toolsLinks to an external site.

 

You need to download the following. 

image.png

 

Help with restoring the dump database.

Vidoe available here. 

Links to an external site.

 

Note: For question 2, one or more query may not return any results.

Note: In Mong DB, field names are case sensitive.  

    Use mongorestore.exe to restore the dump of the Northwind database. (20 points)
        Use the dump file to have the database restored. Look at the utility section of the material provided to learn how to use a dump to restore the database. northwind_dump.zip 


Microsoft Windows [Version 10.0.19045.3693]
(c) Microsoft Corporation. All rights reserved.

C:\Users\kevinbell4>cd C:\Program Files\MongoDB\Server\7.0\bin

C:\Program Files\MongoDB\Server\7.0\bin>mongorestore.exe --host=localhost --db=Northwind2 "C:\Users\kevinbell4\Downloads\northwind"

2024-07-18T10:06:36.791-0600    The --db and --collection flags are deprecated for this use-case; please use --nsInclude instead, i.e. with --nsInclude=${DATABASE}.${COLLECTION}

2024-07-18T10:06:36.793-0600    building a list of collections to restore from C:\Users\kevinbell4\Downloads\northwind dir

2024-07-18T10:06:36.794-0600    reading metadata for Northwind2.orders from C:\Users\kevinbell4\Downloads\northwind\orders.metadata.json

2024-07-18T10:06:36.840-0600    restoring Northwind2.orders from C:\Users\kevinbell4\Downloads\northwind\orders.bson

2024-07-18T10:06:36.857-0600    finished restoring Northwind2.orders (11 documents, 0 failures)

2024-07-18T10:06:36.858-0600    no indexes to restore for collection Northwind2.orders

2024-07-18T10:06:36.858-0600    11 document(s) restored successfully. 0 document(s) failed to restore.

C:\Program Files\MongoDB\Server\7.0\bin>

![p](https://github.com/bell-kevin/mongoDBqueriesCS3550/blob/main/A9_kevin_bell.PNG)

        Download northwind_dump.zip
    Write the following mongo queries for the Northwind database.
        List all the orders in the northwind database. 
        List all the orders placed by the customer with customer id: VINET
        List all the orders served by the employee with the last name "Buchanan". 
        List all the orders either served by the employee with the last name "Buchanan" or served by the shipper "Federal Shipping". 
        List customer id and company name for orders that were shipped by "Federal Shipping". 
        List ObjectID of order,  order-date, required-date, shipping date and shipper name for all the orders that are placed in 1997 or after. 
        List customer id and company name of all the customers who ordered the product with the product name "Louisiana Fiery Hot Pepper Sauce".  
        List CustomerID and Company Name of customer for all the orders with freight value greater than 50. 
         Consider following select query in SQL. select * from Orders
        inner join [Order Details] on Orders.OrderID = [Order Details].OrderID
        inner join Products on Products.ProductID = [Order Details].ProductID
        where ProductName = 'Chang'. Write an equivalent mongo query for the given database. 
         Consider the following select query in SQL. select * from Orders
        inner join [Order Details] on Orders.OrderID = [Order Details].OrderID
        inner join Products on Products.ProductID = [Order Details].ProductID
        inner join Shippers on Shippers.ShipperID = Orders.ShipVia
        where ProductName = 'Chang' or Shippers.CompanyName = 'Federal Shipping'. Write an equivalent mong query for the given database. 

Submission Instructions:

    A9_first_last.bmp/jpeg/png. A screenshot file showing the successful restoration of the dump in Compass. 
    A9_first_last.txt file containing all the queries. Make sure that you number your queries correctly. You don't need to submit any results. 

Assignment 9 - Basic Mongo Queries		
Assignment 9 - Basic Mongo Queries
Criteria	Ratings	Pts
Use of Dump-Restore to restore the northwind mongo database.
	
10 to >0 pts
Full Marks
0 pts
No Marks
	
/ 10 pts
Northwind mongo database is available and all the queries can be performed on it.
	
10 to >0 pts
Full Marks
0 pts
No Marks
	
/ 10 pts
2.1 First select * query performed correctly.
	
10 to >0 pts
Full Marks
0 pts
No Marks
	
/ 10 pts
2.2 Filtering on Customer.CustomerID on "VINET"
	
10 to >0 pts
Full Marks
0 pts
No Marks
	
/ 10 pts
2.3 Filtering on employee.lastname = "Buchannan"
	
10 to >0 pts
Full Marks
0 pts
No Marks
	
/ 10 pts
2.4 Use of $ or, filtering on 2 different criteria
	
10 to >0 pts
Full Marks
0 pts
No Marks
	
/ 10 pts
2.5.1 Filter by shipper.shipname federal shipping
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.5.2 Projecting by customer id and company name.
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.6.1 Filtering by $gt, Date
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.6.2 projecting orderid, order date, ship date, required date, shipper name.
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.7,1 filtering on product.productname = 'Lousiana Fierry Hot Sauce'
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.7.2 projection by customer.companyname
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.8.1 Filtering by $gt, freight.
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.8.2 Projection by customerid and company name.
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.9.1 Query correctly interpreted for mongo db.
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.9.2 Filtering by Chang
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.10.1 Query correctly interpreted for the mongo database.
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
2.10.2 filtering by $or, product name: Chang, shipper name: federal shipping.
	
5 to >0 pts
Full Marks
0 pts
No Marks
	
/ 5 pts
Total Points: 0

--------------------------------------------------------------------------------------------------------------------------
== We're Using GitHub Under Protest ==

This project is currently hosted on GitHub.  This is not ideal; GitHub is a
proprietary, trade-secret system that is not Free and Open Souce Software
(FOSS).  We are deeply concerned about using a proprietary system like GitHub
to develop our FOSS project. I have a [website](https://bellKevin.me) where the
project contributors are actively discussing how we can move away from GitHub
in the long term.  We urge you to read about the [Give up GitHub](https://GiveUpGitHub.org) campaign 
from [the Software Freedom Conservancy](https://sfconservancy.org) to understand some of the reasons why GitHub is not 
a good place to host FOSS projects.

If you are a contributor who personally has already quit using GitHub, please
email me at **bellKevin@pm.me** for how to send us contributions without
using GitHub directly.

Any use of this project's code by GitHub Copilot, past or present, is done
without our permission.  We do not consent to GitHub's use of this project's
code in Copilot.

![Logo of the GiveUpGitHub campaign](https://sfconservancy.org/img/GiveUpGitHub.png)

<p align="right">(<a href="#readme-top">back to top</a>)</p>
