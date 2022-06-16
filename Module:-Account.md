### ━ dbify.account.fetchAll() (Server)
##### @Objective: Fetches all existing accounts.
```lua
dbify.account.fetchAll({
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

### ━ dbify.account.create() (Server)
##### @Objective: Creates a new account.
```lua
dbify.account.create(accountName, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.account.delete() (Server)
##### @Objective: Deletes an existing account.
```lua
dbify.account.delete(accountName, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.account.setData() (Server)
##### @Objective: Sets account datas of a valid account.
```lua
dbify.account.setData(accountName, {
    --These are account datas to be updated
    {dataName1, dataValue1},
    {dataName2, dataValue2},
    ...
}, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)
```

---

### ━ dbify.account.getData() (Server)
##### @Objective: Retrieves account datas of a valid account.
```lua
dbify.account.getData(accountName, {
    --These are account datas to be retrieved
    dataName1,
    dataName2,
    ...
}, callback(result, arguments)
    print(toJSON(result))
    print(toJSON(arguments))
end, ...)
```