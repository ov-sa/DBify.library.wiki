## ━ What's the Objective?

This module provides a custom character management interface to integrate w/ your resources. For servers such as `DayZ`, `Roleplay`, `RPG`, `Arenas` where clients can create multiple character under their account, this module comes into the play!

## ━ APIs

> ### ⚠️ Disclaimer:
> #### 📌 [**Recommended API Usage**](https://github.com/ov-sa/DBify-Library/wiki/Glossary:-FAQs#-whats-recommended-way-to-use-module-apis)

### ━ dbify.character.fetchAll() (Server)
##### @Objective: Fetches all existing characters.
```lua
local table: result, table: arguments = dbify.character.fetchAll(
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
  },
  table: arguments
)
```

---

### ━ dbify.character.create() (Server)
##### @Objective: Creates a new character.
```lua
local int: characterID, table: arguments = dbify.character.create(
  table: arguments
)
```

---

### ━ dbify.character.delete() (Server)
##### @Objective: Deletes an existing character.
```lua
local bool: result, table: arguments = dbify.character.delete(
  int: characterID,
  table: arguments
)
```

---

### ━ dbify.character.setData() (Server)
##### @Objective: Sets character datas of a valid character.
```lua
local bool: result, table: arguments = dbify.character.setData(
  int: characterID,
  table: {
    --These are columns that has to be updated w/ their respective values
    {string: columnName, ~: columnValue},
    ...
  },
  table: arguments
)
```

---

### ━ dbify.character.getData() (Server)
##### @Objective: Retrieves character datas of a valid character.
```lua
local table: result, table: arguments = dbify.character.getData(
  int: characterID,
  table: {
    --These are columns whose values are to be retrieved
    string: columnName,
    ...
  },
  table: arguments
)
```