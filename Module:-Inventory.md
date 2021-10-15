### ━ dbify.inventory.fetchAll()
##### @Objective: Fetches all existing inventories.
```lua
dbify.inventory.fetchAll({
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

### ━ dbify.inventory.ensureItems()
##### @Objective: Ensures/Whitelists inventory's items.
```lua
dbify.inventory.ensureItems({
    --These are items to be ensured
    ["helmet"] = true,
    ["vest"] = true,
    ["backpack"] = true
}, callback(inventoryID, arguments)
    print(tostring(inventoryID))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.inventory.create()
##### @Objective: Creates a new inventory.
```lua
dbify.inventory.create(inventory, callback(inventoryID, arguments)
    print(tostring(inventoryID))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.inventory.delete()
##### @Objective: Deletes an existing inventory.
```lua
dbify.inventory.delete(inventoryID, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.inventory.setData()
##### @Objective: Sets inventory datas of a valid inventory.
```lua
dbify.inventory.setData(inventoryID, {
    --These are inventory datas to be updated
    {dataName1, dataValue1},
    {dataName2, dataValue2},
    ...
}, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.inventory.getData()
##### @Objective: Retrieves inventory datas of a valid inventory.
```lua
dbify.inventory.getData(inventoryID, {
    --These are inventory datas to be retrieved
    dataName1,
    dataName2,
    ...
}, callback(result, arguments)
    print(toJSON(result))
    print(toJSON(arguments))
end, ...)
```