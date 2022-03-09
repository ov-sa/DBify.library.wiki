---

## ━ How to get started?

1. Head over to [DBify's Releases](https://github.com/ov-sa/DBify-Library/releases) and download the latest build.
2. Drag and drop the **\[Library\]** folder into your `YourMTAFolder\server\mods\deathmatch\resources` after unzipping.
3. Head over to `dbify_library/settings/server.lua` and modify your MySQL credentials within the `dbSettings`.
    ```lua
    dbSettings = {
        username = "",
        password = "",
        database = "",
        host = "",
        port = "3306",
        options = ""
    }
    ```
4. Type `refresh` in the console to load the library.
5. Type `start dbify_library` in the console and the library shall be successfully started. [**Note: Make sure this library should be started prior to scripts using it**]
6. Presuming you have installed the library, this page guides you on how to get started with the framework!
7. Initialize **DBify's** module within the resource you want to use it.

---

## ━ How to Initialize the Module?

Add the below code once in either of the server-sided `.lua` script of the resource you want to use within:

```lua
--Declare it globally only once
loadstring(exports.dbify_library:fetchImports())()
```

---

## ━ How to turn off auto Account/Serial synchronization?

Head over to `dbify_library/settings/server.lua` and modify synchronization settings within the `syncSettings`.
```lua
syncSettings = {
    syncAccounts = true,
    syncSerials = true
}

```

---

## ━ How to find Module's APIs?
Head over to the sidebar (**Modules**) and select the module you want to view further more about.