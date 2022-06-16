### ━ dbify.vehicle.fetchAll() (Server)
##### @Objective: Fetches all existing vehicles.
```lua
dbify.vehicle.fetchAll({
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

### ━ dbify.vehicle.create() (Server)
##### @Objective: Creates a new vehicle.
```lua
dbify.vehicle.create(callback(vehicleID, arguments)
    print(tostring(vehicleID))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.vehicle.delete() (Server)
##### @Objective: Deletes an existing vehicle.
```lua
dbify.vehicle.delete(vehicleID, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.vehicle.setData() (Server)
##### @Objective: Sets vehicle datas of a valid vehicle.
```lua
dbify.vehicle.setData(vehicleID, {
    --These are vehicle datas to be updated
    {dataName1, dataValue1},
    {dataName2, dataValue2},
    ...
}, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.vehicle.getData() (Server)
##### @Objective: Retrieves vehicle datas of a valid vehicle.
```lua
dbify.vehicle.getData(vehicleID, {
    --These are vehicle datas to be retrieved
    dataName1,
    dataName2,
    ...
}, callback(result, arguments)
    print(toJSON(result))
    print(toJSON(arguments))
end, ...)
```