## ━ What's the Objective?

This module provides a custom vehicle management interface to integrate w/ your resources.

For servers such as `DayZ`, `Roleplay`, `RPG`, `Arenas` where saving vehicles makes sense, this module comes into the play!

## ━ APIs
> #### 📌 [**Recommended API Usage**](https://github.com/ov-sa/DBify-Library/wiki/Glossary:-FAQs#-whats-recommended-way-to-use-module-apis)

### ━ dbify.vehicle.fetchAll() (Server)
##### @Objective: Fetches all existing vehicles.
```lua
local table: result, table: arguments = self:await(dbify.vehicle.fetchAll(
  thread: self,
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
  },
  table: arguments
))
```

---

### ━ dbify.vehicle.create() (Server)
##### @Objective: Creates a new vehicle.
```lua
local int: vehicleID, table: arguments = self:await(dbify.vehicle.create(
  thread: self,
  table: arguments
))
```

---

### ━ dbify.vehicle.delete() (Server)
##### @Objective: Deletes an existing vehicle.
```lua
local bool: result, table: arguments = self:await(dbify.vehicle.delete(
  thread: self,
  int: vehicleID,
  table: arguments
))
```

---

### ━ dbify.vehicle.setData() (Server)
##### @Objective: Sets vehicle datas of a valid vehicle.
```lua
local bool: result, table: arguments = self:await(dbify.vehicle.setData(
  thread: self,
  int: vehicleID,
  table: {
    --These are columns that has to be updated w/ their respective values
    {string: columnName, ~: columnValue},
    ...
  },
  table: arguments
))
```

---

### ━ dbify.vehicle.getData() (Server)
##### @Objective: Retrieves vehicle datas of a valid vehicle.
```lua
local table: result, table: arguments = self:await(dbify.vehicle.getData(
  thread: self,
  int: vehicleID,
  table: {
    --These are columns whose values are to be retrieved
    string: columnName,
    ...
  },
  table: arguments
))
```