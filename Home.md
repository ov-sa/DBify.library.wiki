---

## ━ How to get started?

1. Head over to [Assetify's Releases](https://github.com/ov-sa/Assetify-Library/releases) and install the latest build (If you haven't).
2. Head over to [DBify's Releases](https://github.com/ov-sa/DBify-Library/releases) and download the latest build.
3. Drag and drop the **module** folder into your `YourMTAFolder/server/mods/deathmatch/resources/[Library]/assetify_library/files/assets` after unzipping.
4. Head over to `assetify_library/files/assets/module/DBify_Library/dep/connection.lua` and modify your MySQL credentials.
    ```lua
    credentials = {
        username = "",
        password = "",
        database = "",
        host = "",
        port = "3306",
        options = ""
    }
    ```
5. Add `-: "DBify_Library"` into `assetify_library/files/assets/module/manifest.vcl`.
6. Restart `assetify_library` to load the module.
7. Presuming you have installed the library, this page guides you on how to get started with the library!
8. Initialize **DBify's** module within the resource you want to use it.

---

## ━ How to Initialize the Module?

Add the below code once in either of the shared `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.assetify_library:import("scheduler"))()

assetify.scheduler.execOnModuleLoad(function()
  assetify.loadModule("DBify_Library", {"shared", "server"})
end)
```

---

## ━ How to toggle Account/Serial Sync?

Head over to `assetify_library/files/assets/module/DBify_Library/dep/connection.lua` and modify synchronization settings as per your requirements.
```lua
syncAccount = true
syncSerial = true
```

---

## ━ How to find Module APIs?
Head over to the sidebar (**Modules**) and select the module you want to view further more about.

---

## ━ How to use provided APIs?
DBify's APIs are recommended to be used w/n [`try`](https://github.com/ov-sa/Assetify-Library/wiki/Feature:-Threader#-assetifythreadtry-shared) scope to catch exceptions as such indicated below:**
```lua
--Creates an async environment via Assetify's thread module for API usage
async(function(self)
  --Safely execute all our APIs without aborting our main thread
  local result = try({
    exec = function(self)
      --Use all DBify APIs in here inorder to catch exceptions
      local tableName = "mytable"
      local isTableExisting = dbify.mysql.table.isValid(tableName)
      if not isTableExisting then return false end
      return dbify.mysql.table.fetchContents(tableName)
    end,

    catch = function(error)
      --Any error in the above handle shall terminate & trigger this catch block
      print(error)
      return false
    end
  })

  if not result then return false end
  print("Query Results:")
  iprint(result)
end):resume()
```