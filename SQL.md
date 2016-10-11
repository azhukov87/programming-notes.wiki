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