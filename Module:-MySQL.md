## ━ What's the Objective?

This module simulates and mimics `Sequelize` (ORM) like simple, efficient & reliable MySQL management. All APIs are in asynchronous and ORM format; Thus, are supposed to be used in conjunction w/ Assetify's [thread](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Threader) module.

Wait no more, switch to DBify and eliminate the extra hassle & worries regarding [sql-injection](https://www.w3schools.com/sql/sql_injection.asp) & server freezing/network-trouble; Let DBify increase your productivity & manage it for you right out of the box😉.

## ━ APIs
> ### ⚠️ Recommendation:
> **Prefer using APIs w/n [`try`](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Threader#-assetifythreadtry-shared) scope to catch exceptions as indicated below:**
```lua
--Creates an async environment via Assetify's thread module for API usage
async(function(self)
  --Safely execute all our APIs without aborting our main thread
  local result = try({
    exec = function(self)
      --Use all DBify APIs in here inorder to catch exceptions
      local tableName = "mytable"
      local isTableExisting = dbify.mysql.table.isValid(tableName)
      if not isTableExisting then return false end
      return dbify.mysql.table.fetchContents(tableName)
    end,

    catch = function(error)
      --Any error in the above handle shall terminate & trigger this catch block
      print(error)
      return false
    end
  })

  if not result then return false end
  print("Query Results:")
  iprint(result)
end):resume()
```

### ━ dbify.mysql.table.isValid() (Server)
##### @Objective: Validates the existence of a MySQL table.
```lua
local bool: result, table: arguments = dbify.mysql.table.isValid(
  string: tableName,
  ~: ...arguments
)
```

---

### ━ dbify.mysql.table.fetchContents() (Server)
##### @Objective: Fetches desired contents of a valid MySQL table.
```lua
local table: result, table: arguments = dbify.mysql.table.fetchContents(
  string: tableName,
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
    ...
  },
  ~: ...arguments
)
```

---

### ━ dbify.mysql.column.isValid() (Server)
##### @Objective: Validates the existence of column of a valid MySQL table.
```lua
local bool: result, table: arguments = dbify.mysql.column.isValid(
  string: tableName,
  string: columnName,
  string: columnName,
  ~: ...arguments
)
  ~: ...arguments
)
```

---

### ━ dbify.mysql.column.areValid() (Server)
##### @Objective: Validates the existence of multiple columns of a valid MySQL table.
```lua
local bool: result, table: arguments = dbify.mysql.column.areValid(
  string: tableName,
  table: {
    --These are column names that has to be validated
    string: columnName,
    ...
  },
  ~: ...arguments
)
```

---

### ━ dbify.mysql.column.delete()
##### @Objective: Deletes specified columns of a valid MySQL table.
```lua
local bool: result, table: arguments = dbify.mysql.column.delete(
  string: tableName,
  table: {
    --These are column names that has to be deleted
    string: columnName,
    ...
  },
  ~: ...arguments
)
```

---

### ━ dbify.mysql.data.set() (Server)
##### @Objective: Sets column datas of a valid MySQL table.
```lua
local bool: result, table: arguments = dbify.mysql.data.set(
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
  ~: ...arguments
)
```

---

### ━ dbify.mysql.data.get() (Server)
##### @Objective: Retrieves column datas of a valid MySQL table.
```lua
local table: result, table: arguments = dbify.mysql.data.get(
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
  ~: ...arguments
)
```