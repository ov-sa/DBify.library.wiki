## ━ What's the Objective?

This module simulates and mimics `Sequelize` (ORM) like simple, efficient & reliable MySQL management. All APIs are in asynchronous and ORM format; Thus, are supposed to be used in conjunction w/ Assetify's [thread](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Threader) module.

Wait no more, switch to DBify and eliminate the extra hassle & worries regarding [sql-injection](https://www.w3schools.com/sql/sql_injection.asp) & server freezing/network-trouble; Let DBify increase your productivity & manage it for you right out of the box😉.

## ━ APIs

> ### ⚠️ Disclaimer:
> **Syntax #2 should only be used in conjunction w/ [thread](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Threader)**

### ━ dbify.mysql.table.isValid() (Server)
##### @Objective: Validates the existence of a MySQL table.
```lua
--Syntax #1:
local bool: state = dbify.mysql.table.isValid(
  string: tableName,
  function: callback(bool: result, table: arguments),
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.mysql.table.isValid(
  thread: self,
  string: tableName,
  table: arguments
))
```

---

### ━ dbify.mysql.table.fetchContents() (Server)
##### @Objective: Fetches complete contents of a valid MySQL table.
```lua
--Syntax #1:
local bool: state = dbify.mysql.table.fetchContents(
  string: tableName,
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
    ...
  },
  function: callback(table: result, table: arguments),
  table: arguments
)

--Syntax #2:
local table: result, table: arguments = self:await(dbify.mysql.table.fetchContents(
  thread: self,
  string: tableName,
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
    ...
  },
  table: arguments
))
```

---

### ━ dbify.mysql.column.isValid() (Server)
##### @Objective: Validates the existence of column of a valid MySQL table.
```lua
--Syntax #1:
local bool: state = dbify.mysql.column.isValid(
  string: tableName,
  string: columnName,
  function: callback(bool: result, table: arguments),
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.mysql.column.isValid(
  thread: self,
  string: tableName,
  string: columnName,
  table: arguments
))
```

---

### ━ dbify.mysql.column.areValid() (Server)
##### @Objective: Validates the existence of multiple columns of a valid MySQL table.
```lua
--Syntax #1:
local bool: state = dbify.mysql.column.areValid(
  string: tableName,
  table: {
    --These are column names that has to be validated
    string: columnName,
    ...
  },
  function: callback(bool: result, table: arguments),
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.mysql.column.areValid(
  thread: self,
  string: tableName,
  table: {
    --These are column names that has to be validated
    string: columnName,
    ...
  },
  table: arguments
))
```

---

### ━ dbify.mysql.column.delete()
##### @Objective: Deletes columns of a valid MySQL table.
```lua
--Syntax #1:
local bool: state = dbify.mysql.column.delete(
  string: tableName,
  table: {
    --These are column names that has to be deleted
    string: columnName,
    ...
  },
  function: callback(bool: result, table: arguments),
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.mysql.column.delete(
  thread: self,
  string: tableName,
  table: {
    --These are column names that has to be deleted
    string: columnName,
    ...
  },
  table: arguments
))
```

---

### ━ dbify.mysql.data.set() (Server)
##### @Objective: Sets column datas of a valid MySQL table & columns.
```lua
--Syntax #1:
local bool: state = dbify.mysql.data.set(
  string: tableName,
  table: {
    --These are columns that has to be updated w/ their respective values
    {string: columnName, ~: columnValue},
    ...
  },
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
    ...
  },
  function: callback(bool: result, table: arguments),
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.mysql.data.set(
  thread: self,
  string: tableName,
  table: {
    --These are columns that has to be updated w/ their respective values
    {string: columnName, ~: columnValue},
    ...
  },
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
    ...
  },
  table: arguments
))
```

---

### ━ dbify.mysql.data.get() (Server)
##### @Objective: Retrieves column datas of a valid MySQL table.
```lua
--Syntax #1:
local bool: state = dbify.mysql.data.get(
  string: tableName,
  table: {
    --These are columns whose values are to be retrieved
    string: columnName,
    ...
  },
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
    ...
  },
  bool: isSoloFetch, --Enabling this returns only first row of the retrieved result
  function: callback(table: result, table: arguments),
  table: arguments
)

--Syntax #2:
local table: result, table: arguments = self:await(dbify.mysql.data.get(
  thread: self,
  string: tableName,
  table: {
    --These are columns whose values are to be retrieved
    string: columnName,
    ...
  },
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
    ...
  },
  bool: isSoloFetch, --Enabling this returns only first row of the retrieved result
  table: arguments
))
```