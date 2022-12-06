## ━ What's the Objective?

This module provides a custom inventory management interface to integrate w/ your resources. For servers such as `DayZ`, `Roleplay`, `RPG` efficient & reliable inventory management is essentially needed due to gamemodes being centralized on it.

## ━ APIs

> ### ⚠️ Disclaimer:
> **Syntax #2 should only be used in conjunction w/ [thread](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Threader)**

### ━ dbify.inventory.fetchAll() (Server)
##### @Objective: Fetches all existing inventories.
```lua
--Syntax #1:
local bool: state = dbify.inventory.fetchAll(
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
  },
  function: callback(table: result, table: arguments),
  table: arguments
)

--Syntax #2:
local table: result, table: arguments = self:await(dbify.inventory.fetchAll(
  thread: self,
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
  },
  table: arguments
))
```

---

### ━ dbify.inventory.ensureItems() (Server)
##### @Objective: Ensures/Whitelists inventory's items.
```lua
--Syntax #1:
local bool: state = dbify.inventory.ensureItems(
  table: {
    --These are items that has to be ensured
    [string: itemName] = true,
    ...
  },
  function: callback(bool: result, table: arguments),
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.inventory.ensureItems(
  thread: self,
  table: {
    --These are items that has to be ensured
    [string: itemName] = true,
    ...
  },
  table: arguments
))
```

---

### ━ dbify.inventory.create() (Server)
##### @Objective: Creates a new inventory.
```lua
--Syntax #1:
local bool: state = dbify.inventory.create(
  function: callback(int: inventoryID, table: arguments),
  table: arguments
)

--Syntax #2:
local int: inventoryID, table: arguments = self:await(dbify.inventory.create(
  thread: self,
  table: arguments
))
```

---

### ━ dbify.inventory.delete() (Server)
##### @Objective: Deletes an existing inventory.
```lua
--Syntax #1:
local bool: state = dbify.inventory.delete(
  int: inventoryID,
  function: callback(bool: result, table: arguments),
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.inventory.delete(
  thread: self,
  int: inventoryID,
  table: arguments
))
```

---

### ━ dbify.inventory.setData() (Server)
##### @Objective: Sets inventory datas of a valid inventory.
```lua
--Syntax #1:
local bool: state = dbify.inventory.setData(
  int: inventoryID,
  table: {
    --These are columns that has to be updated w/ their respective values
    {string: columnName, ~: columnValue},
    ...
  },
  function: callback(bool: result, table: arguments),
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.inventory.setData(
  thread: self,
  int: inventoryID,
  table: {
    --These are columns that has to be updated w/ their respective values
    {string: columnName, ~: columnValue},
    ...
  },
  table: arguments
))
```

---

### ━ dbify.inventory.getData() (Server)
##### @Objective: Retrieves inventory datas of a valid inventory.
```lua
--Syntax #1:
local bool: state = dbify.inventory.getData(
  int: inventoryID,
  table: {
    --These are columns whose values are to be retrieved
    string: columnName,
    ...
  },
  function: callback(table: result, table: arguments),
  table: arguments
)

--Syntax #2:
local table: result, table: arguments = self:await(dbify.inventory.getData(
  thread: self,
  int: inventoryID,
  table: {
    --These are columns whose values are to be retrieved
    string: columnName,
    ...
  },
  table: arguments
))
```

---

### ━ dbify.inventory.item.add() (Server)
##### @Objective: Adds an ensured item into a valid inventory.
```lua
--Syntax #1:
local bool: state = dbify.inventory.item.add(
  int: inventoryID,
  table: {
    --These are items that has to be added to the inventory w/ their respective counts
    {string: itemName, int: itemCount},
    ...
  },
  function: callback(bool: result, table: arguments),
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.inventory.item.add(
  thread: self,
  int: inventoryID,
  table: {
    --These are items that has to be added to the inventory w/ their respective counts
    {string: itemName, int: itemCount},
    ...
  },
  table: arguments
))
```

---

### ━ dbify.inventory.item.remove() (Server)
##### @Objective: Removes an ensured item from a valid inventory.
```lua
--Syntax #1:
local bool: state = dbify.inventory.item.remove(
  int: inventoryID,
  table: {
    --These are items that has to be removed from the inventory w/ their respective counts
    {string: itemName, int: itemCount},
    ...
  },
  function: callback(bool: result, table: arguments),
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.inventory.item.remove(
  thread: self,
  int: inventoryID,
  table: {
    --These are items that has to be removed from the inventory w/ their respective counts
    {string: itemName, int: itemCount},
    ...
  },
  table: arguments
))
```

---

### ━ dbify.inventory.item.setProperty() (Server)
##### @Objective: Sets item properties of ensured items.
```lua
--Syntax #1:
local bool: state = dbify.inventory.item.setProperty(
  int: inventoryID,
  table: {
    --These are items whose properties are to be updated
    string: itemName,
    ...
  },
  table: {
    --These are item properties that has to be updated for specified items w/ their respective values
    {string: propertyName, ~: propertyValue},
    ...
  },
  function: callback(bool: result, table: arguments),
  bool: cloneTable, --Enabling this forces query to clone the passed table to avoid manipulation of original table
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.inventory.item.setProperty(
  thread: self,
  int: inventoryID,
  table: {
    --These are items whose properties are to be updated
    string: itemName,
    ...
  },
  table: {
    --These are item properties that has to be updated for specified items w/ their respective values
    {string: propertyName, ~: propertyValue},
    ...
  },
  bool: cloneTable, --Enabling this forces query to clone the passed table to avoid manipulation of original table
  table: arguments
))
```

---

### ━ dbify.inventory.item.getProperty() (Server)
##### @Objective: Retrieves item properties of ensured items.
```lua
--Syntax #1:
local bool: state = dbify.inventory.item.getProperty(
  int: inventoryID,
  table: {
    --These are items whose properties are to be retrieved
    string: itemName,
    ...
  },
  table: {
    --These are item properties that has to be retrieved for specified items
    string: propertyName,
    ...
  },
  function: callback(table: result, table: arguments),
  bool: cloneTable, --Enabling this forces query to clone the passed table to avoid manipulation of original table
  table: arguments
)

--Syntax #2:
local table: result, table: arguments = self:await(dbify.inventory.item.getProperty(
  thread: self,
  int: inventoryID,
  table: {
    --These are items whose properties are to be retrieved
    string: itemName,
    ...
  },
  table: {
    --These are item properties that has to be retrieved for specified items
    string: propertyName,
    ...
  },
  bool: cloneTable, --Enabling this forces query to clone the passed table to avoid manipulation of original table
  table: arguments
))
```

---

### ━ dbify.inventory.item.setData() (Server)
##### @Objective: Sets item datas of ensured items.
```lua
--Syntax #1:
local bool: state = dbify.inventory.item.setData(
  int: inventoryID,
  table: {
    --These are items whose datas are to be updated
    string: itemName,
    ...
  },
  table: {
    --These are item datas that has to be updated for specified items w/ their respective values
    {string: dataName, ~: dataValue},
    ...
  },
  function: callback(bool: result, table: arguments),
  bool: cloneTable, --Enabling this forces query to clone the passed table to avoid manipulation of original table
  table: arguments
)

--Syntax #2:
local bool: result, table: arguments = self:await(dbify.inventory.item.setData(
  thread: self,
  int: inventoryID,
  table: {
    --These are items whose datas are to be updated
    string: itemName,
    ...
  },
  table: {
    --These are item datas that has to be updated for specified items w/ their respective values
    {string: dataName, ~: dataValue},
    ...
  },
  bool: cloneTable, --Enabling this forces query to clone the passed table to avoid manipulation of original table
  table: arguments
))
```

---

### ━ dbify.inventory.item.getData() (Server)
##### @Objective: Retrieves item datas of ensured items.
```lua
--Syntax #1:
local bool: state = dbify.inventory.item.getData(
  int: inventoryID,
  table: {
    --These are items whose datas are to be retrieved
    string: itemName,
    ...
  },
  table: {
    --These are item datas whose values are to be retrieved
    string: dataName,
    ...
  },
  function: callback(table: result, table: arguments),
  bool: cloneTable, --Enabling this forces query to clone the passed table to avoid manipulation of original table
  table: arguments
)

--Syntax #2:
local table: result, table: arguments = self:await(dbify.inventory.item.getData(
  thread: self,
  int: inventoryID,
  table: {
    --These are items whose datas are to be retrieved
    string: itemName,
    ...
  },
  table: {
    --These are item datas whose values are to be retrieved
    string: dataName,
    ...
  },
  bool: cloneTable, --Enabling this forces query to clone the passed table to avoid manipulation of original table
  table: arguments
))
```