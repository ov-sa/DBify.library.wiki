## ━ What's the Objective?

This module synchronizes built in MTA serials w/ MySQL & provides a management interface to integrate w/ your resources.

Module can either be used for custom serials (Automated sync has to be disabled) or work in correlation with default serials otherwise (Automated sync has to be enabled). For modifying automated sync's state [refer](https://github.com/ov-sa/DBify-Library/wiki#-how-to-toggle-accountserial-sync).

## ━ APIs
> #### 📌 [**Recommended API Usage**](https://github.com/ov-sa/DBify-Library/wiki/Glossary:-FAQs#-whats-recommended-way-to-use-module-apis)

### ━ dbify.serial.fetchAll() (Server)
##### @Objective: Fetches all existing serials.
```lua
local table: result, table: arguments = self:await(dbify.serial.fetchAll(
  thread: self,
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
  },
  table: arguments
))
```

---

### ━ dbify.serial.create() (Server)
##### @Objective: Creates a new serial.
```lua
local bool: result, table: arguments = self:await(dbify.serial.create(
  thread: self,
  string: serial,
  table: arguments
))
```

---

### ━ dbify.serial.delete() (Server)
##### @Objective: Deletes an existing serial.
```lua
local bool: result, table: arguments = self:await(dbify.serial.delete(
  thread: self,
  string: serial,
  table: arguments
))
```

---

### ━ dbify.serial.setData() (Server)
##### @Objective: Sets serial datas of a valid serial.
```lua
local bool: result, table: arguments = self:await(dbify.serial.setData(
  thread: self,
  string: serial,
  table: {
    --These are columns that has to be updated w/ their respective values
    {string: columnName, ~: columnValue},
    ...
  },
  table: arguments
))
```

---

### ━ dbify.serial.getData() (Server)
##### @Objective: Retrieves serial datas of a valid serial.
```lua
local table: result, table: arguments = self:await(dbify.serial.getData(
  thread: self,
  string: serial,
  table: {
    --These are columns whose values are to be retrieved
    string: columnName,
    ...
  },
  table: arguments
))
```