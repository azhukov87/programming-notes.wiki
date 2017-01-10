### Find all tables containing column with specified name?

`SELECT c.name AS ColName, t.name AS TableName` <br />
`FROM sys.columns c` <br />
    `JOIN sys.tables t ON c.object_id = t.object_id` <br />
`WHERE c.name LIKE '%colName%'` <br />

### What is ...?

`SET ANSI_NULLS ON` <br />
`GO`

`SET QUOTED_IDENTIFIER ON` <br />
`GO`

### What are OLTP and OLAP and DWH. What is the difference between them?

[http://stackoverflow.com/questions/21900185/what-are-oltp-and-olap-what-is-the-difference-between-them](http://stackoverflow.com/questions/21900185/what-are-oltp-and-olap-what-is-the-difference-between-them)<br\>
[https://en.wikipedia.org/wiki/Online_transaction_processing](https://en.wikipedia.org/wiki/Online_transaction_processing)
<br\>
[https://en.wikipedia.org/wiki/Data_warehouse](https://en.wikipedia.org/wiki/Data_warehouse)

### Data warehouses versus operational systems<br\>
[https://en.wikipedia.org/wiki/Data_warehouse#Data_warehouses_versus_operational_systems](https://en.wikipedia.org/wiki/Data_warehouse#Data_warehouses_versus_operational_systems)
