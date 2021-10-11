### 📚 MySQL Module
---
```lua
--Objective: Validates the existence of a MySQL table
dbify.mysql.table.isValid(tableName, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)


--Objective: Fetches complete contents of a valid MySQL table
dbify.mysql.table.fetchContents(tableName, callback(result, arguments)
    print(toJSON(result))
    print(toJSON(arguments))
end, ...)


--Objective: Validates the existence of column of a valid MySQL table
dbify.mysql.column.isValid(tableName, columnName, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)


--Objective: Validates the existence of multiple columns of a valid MySQL table
dbify.mysql.column.areValid(tableName, columns, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)


--Objective: Sets column datas of valid MySQL table & columns
dbify.mysql.data.set(tableName, {
    --These are column datas to be updated
    {data_columnName1, data_columnValue1},
    {data_columnName2, data_columnValue2},
    ...
}, {
    --These are key datas to be used for the condition query
    {key_columnName1, key_columnValue1},
    {key_columnName2, key_columnValue2},
    ...
}, callback(result, arguments)
    print(tostring(result))
    print(toJSON(arguments))
end, ...)


--Objective: Retrieves column datas of a valid MySQL table
dbify.db.data.get(tableName, {
    --These are column datas to be retrieved
    data_columnName1,
    data_columnName2,
    ...
}, {
    --These are key datas to be used for the condition query
    {key_columnName1, key_columnValue1},
    {key_columnName2, key_columnValue2},
    ...
}, isSoloFetch, callback(result, arguments)
    print(toJSON(result))
    print(toJSON(arguments))
end, ...)
```