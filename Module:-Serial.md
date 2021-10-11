```

## ━ Module APIs

### 📚 Serial Module
---
```lua
--Objective: Fetches all existing serials
dbify.serial.fetchAll(callback(result, arguments)
    print(toJSON(result))
    print(toJSON(arguments))
end, ...)


--Objective: Adds a new serial
dbify.serial.add(serial, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)


--Objective: Deletes an existing serial
dbify.serial.delete(serial, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)


--Objective: Sets serial datas of a valid serial
dbify.serial.setData(serial, {
    --These are serial datas to be updated
    {dataName1, dataValue1},
    {dataName2, dataValue2},
    ...
}, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)


--Objective: Retrieves serial datas of a valid serial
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