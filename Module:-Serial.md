### ━ dbify.serial.fetchAll() (Server)
##### @Objective: Fetches all existing serials.
```lua
dbify.serial.fetchAll({
    --These are key datas to be used for the condition query (Optional)
    {key_columnName1, key_columnValue1},
    {key_columnName2, key_columnValue2},
    ...
}, callback(result, arguments)
    print(toJSON(result))
    print(toJSON(arguments))
end, ...)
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