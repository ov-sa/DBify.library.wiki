### ━ dbify.serial.fetchAll() (Server)
##### @Objective: Fetches all existing serials.
```lua
--Syntax #1:
local bool: state = dbify.serial.fetchAll(
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
  },
  function: callback(table: result, table: arguments),
  ~: ...arguments
)

--Syntax #2:
local table: result, table: arguments = self:await(dbify.serial.fetchAll(
  thread: self,
  table: {
    --These are conditional datas that has to be used for the query
    {string: columnName, ~: columnValue},
  },
  ~: ...arguments
))
```

---

### ━ dbify.serial.create() (Server)
##### @Objective: Creates a new serial.
```lua
dbify.serial.create(serial, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.serial.delete() (Server)
##### @Objective: Deletes an existing serial.
```lua
dbify.serial.delete(serial, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.serial.setData() (Server)
##### @Objective: Sets serial datas of a valid serial.
```lua
dbify.serial.setData(serial, {
    --These are serial datas to be updated
    {dataName1, dataValue1},
    {dataName2, dataValue2},
    ...
}, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.serial.getData() (Server)
##### @Objective: Retrieves serial datas of a valid serial.
```lua
dbify.serial.getData(serial, {
    --These are serial datas to be retrieved
    dataName1,
    dataName2,
    ...
}, callback(result, arguments)
    print(toJSON(result))
    print(toJSON(arguments))
end, ...)
```