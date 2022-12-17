### ━ dbify.createModule() (Server)
##### @Objective: Creates a fresh custom dbify module as per specified structure.
```lua
local table: cModule = dbify.createModule({
    moduleName = "yourModuleName", --Used for accessing module globally via `dbify.module.yourModuleName`
    tableName = "yourtablename", --Name of table to create for the specified module
    structure = {
        --Structure based on which the table shall be created
        {"id", "BIGINT AUTO_INCREMENT PRIMARY KEY"},
        {"name", "TEXT NOT NULL"},
        {"age", "INT"},
        {"country", "TEXT DEFAULT='N/A'"}
    }
})
```

## ━ Methods

### ━ dbify.module.account.fetchAll() (Server)
##### @Objective: Fetches all existing accounts.
```lua
local table: result, table: arguments = dbify.module.account.fetchAll(
  table: {
    --Conditional datas to be used for the query
    {string: columnName, ~: columnValue},
    ...
  },
  bool: isSoloFetch, --Enabling this returns only first row of the retrieved result
  ~: ...arguments
)
```

---

### ━ dbify.module.account.create() (Server)
##### @Objective: Creates a new account.
```lua
local bool: result, table: arguments = dbify.module.account.create(
  string: accountName,
  ~: ...arguments
)
```

---

### ━ dbify.module.account.delete() (Server)
##### @Objective: Deletes an existing account.
```lua
local bool: result, table: arguments = dbify.module.account.delete(
  string: accountName,
  ~: ...arguments
)
```

---

### ━ dbify.module.account.setData() (Server)
##### @Objective: Sets account datas of a valid account.
```lua
local bool: result, table: arguments = dbify.module.account.setData(
  string: accountName,
  table: {
    --Columns to be updated w/ their respective values
    {string: columnName, ~: columnValue},
    ...
  },
  ~: ...arguments
)
```

---

### ━ dbify.module.account.getData() (Server)
##### @Objective: Retrieves account datas of a valid account.
```lua
local table: result, table: arguments = dbify.module.account.getData(
  string: accountName,
  table: {
    --Columns whose values are to be retrieved
    string: columnName,
    ...
  },
  ~: ...arguments
)
```