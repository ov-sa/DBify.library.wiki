## ━ What's the Objective?

This module provides a custom vehicle management interface to integrate w/ your resources.

For servers such as `DayZ`, `Roleplay`, `RPG`, `Arenas` where saving vehicles makes sense, this module comes into the play!

## ━ APIs
> #### 📌 [**Recommended API Usage**](https://github.com/ov-sa/DBify-Library/wiki/Glossary:-FAQs#-whats-recommended-way-to-use-module-apis)

### ━ dbify.module.vehicle.fetchAll() (Server)
##### @Objective: Fetches all existing vehicles.
```lua
local table: result, table: arguments = dbify.module.vehicle.fetchAll(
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

### ━ dbify.module.vehicle.create() (Server)
##### @Objective: Creates a new vehicle.
```lua
local int: vehicleID, table: arguments = dbify.module.vehicle.create(
  ~: ...arguments
)
```

---

### ━ dbify.module.vehicle.delete() (Server)
##### @Objective: Deletes an existing vehicle.
```lua
local bool: result, table: arguments = dbify.module.vehicle.delete(
  int: vehicleID,
  ~: ...arguments
)
```

---

### ━ dbify.module.vehicle.setData() (Server)
##### @Objective: Sets vehicle datas of a valid vehicle.
```lua
local bool: result, table: arguments = dbify.module.vehicle.setData(
  int: vehicleID,
  table: {
    --Columns to be updated w/ their respective values
    {string: columnName, ~: columnValue},
    ...
  },
  ~: ...arguments
)
```

---

### ━ dbify.module.vehicle.getData() (Server)
##### @Objective: Retrieves vehicle datas of a valid vehicle.
```lua
local table: result, table: arguments = dbify.module.vehicle.getData(
  int: vehicleID,
  table: {
    --Columns whose values are to be retrieved
    string: columnName,
    ...
  },
  ~: ...arguments
)
```