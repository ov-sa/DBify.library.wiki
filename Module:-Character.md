### ━ dbify.character.fetchAll() (Server)
##### @Objective: Fetches all existing characters.
```lua
dbify.character.fetchAll({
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

### ━ dbify.character.create() (Server)
##### @Objective: Creates a new character.
```lua
dbify.character.create(callback(characterID, arguments)
    print(tostring(characterID))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.character.delete() (Server)
##### @Objective: Deletes an existing character.
```lua
dbify.character.delete(characterID, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.character.setData() (Server)
##### @Objective: Sets character datas of a valid character.
```lua
dbify.character.setData(characterID, {
    --These are character datas to be updated
    {dataName1, dataValue1},
    {dataName2, dataValue2},
    ...
}, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.character.getData() (Server)
##### @Objective: Retrieves character datas of a valid character.
```lua
dbify.character.getData(characterID, {
    --These are character datas to be retrieved
    dataName1,
    dataName2,
    ...
}, callback(result, arguments)
    print(toJSON(result))
    print(toJSON(arguments))
end, ...)
```