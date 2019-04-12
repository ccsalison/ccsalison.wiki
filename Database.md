# SQL
* `SELECT DISTINCT Country FROM Customers`\
Select all the different values from the `Country` column in the `Customers` table.

* `SELECT COUNT(DISTINCT Country) FROM Customers;`\
Lists the number of different (distinct) customer countries.

`SELECT * FROM Customers`\
`WHERE Country='Mexico';`

`SELECT * FROM Customers`\
`WHERE CustomerID=1 [AND/OR.NOT] <condition>;`

`<>` or `!\` no equal\
`BETWEEN` Between a certain range\
`LIKE` Search for a pattern\
`IN` To specify multiple possible values for a column

* `SELECT * FROM Customers`\
`ORDER BY Country DESC;`\
selects all customers from the "Customers" table, sorted DESCENDING by the "Country" column