<a id="top"></a>

# **Data Storage**

Sync saved games, user-created levels, debug logs save any bit of data to the player's account, or globally for your game. The clouds are the limit!

## Functions

The following functions are provided for working with cloud data storage:

* [GameJolt_DataStorage_Fetch](data_storage#gamejolt_datastorage_fetch)
* [GameJolt_DataStorage_Fetch_Global](data_storage#gamejolt_datastorage_fetch_global)
* [GameJolt_DataStorage_GetKeys](data_storage#gamejolt_datastorage_getkeys)
* [GameJolt_DataStorage_GetKeys_Global](data_storage#gamejolt_datastorage_getkeys_global)
* [GameJolt_DataStorage_Remove](data_storage#gamejolt_datastorage_remove)
* [GameJolt_DataStorage_Remove_Global](data_storage#gamejolt_datastorage_remove_global)
* [GameJolt_DataStorage_Set](data_storage#gamejolt_datastorage_set)
* [GameJolt_DataStorage_Set_Global](data_storage#gamejolt_datastorage_set_global)
* [GameJolt_DataStorage_Update](data_storage#gamejolt_datastorage_update)
* [GameJolt_DataStorage_Update_Global](data_storage#gamejolt_datastorage_update_global)

## Operations Table

This table shows the operations that the developer can perform on data stored inside the GameJolt cloud storage system.

|Operation|Description|
|----|----|
|`"add"`|Adds the `value` to the current data store item (reals only).|
|`"subtract"`|Subtracts the `value` from the current data store item (reals only).|
|`"multiply"`|Multiplies the `value` by the current data store item (reals only).|
|`"divide"`|Divides the current data store item by the `value` (reals only).|
|`"append"`|Appends the `value` to the current data store item.|
|`"prepend"`|Prepends the `value` to the current data store item.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_DataStorage_Fetch

This function fetches data from the user data storage.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_DataStorage_Fetch(key, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier key of the data|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request fails|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request succeeds

|Key|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value associated with the requested key|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_DataStorage_Fetch("heroLevel",
    function(data)
    {
        heroLevel = real(data);
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform a fetch action to retrieve the **user data** stored with the key `"heroLevel"`, we then provide two methods: the success method will display the value associated with that key and the failure method will show a message with the error information.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_DataStorage_Fetch_Global

This function fetches data from the global data storage.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_DataStorage_Fetch_Global(key, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier key of the data|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request fails|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request succeeds

|Key|Type|Description|
|----|----|----|
|value|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The value associated with the requested key|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_DataStorage_Fetch_Global("lastBossKillCount",
    function(data)
    {
        bossKillCount = real(data);
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform a fetch action to retrieve the **global data** stored with the key `"lastBossKillCount"`, we then provide two methods: the success method will display the value associated with that key and the failure method will show a message with the error information.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_DataStorage_GetKeys

This function fetches keys of data items from the user data storage.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_DataStorage_GetKeys(pattern, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|pattern|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The pattern to apply when querying existing keys|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request fails|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request succeeds

|Key|Type|Description|
|----|----|----|
|keys|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The keys matching the requested pattern|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_DataStorage_GetKeys("*",
    function(array)
    {
        show_message_async(array);
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform a fetch action to retrieve the keys from the **user data storage**, that follow the pattern `"*"` (meaning **all**). We then provide two methods: the success method will display the array of existing keys and the failure method will show a message with the error information.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_DataStorage_GetKeys_Global

This function fetches keys of data items from the global data storage.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_DataStorage_GetKeys_Global(pattern, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|pattern|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The pattern to apply when querying existing keys|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request fails|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request succeeds

|Key|Type|Description|
|----|----|----|
|keys|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The keys matching the requested pattern|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_DataStorage_GetKeys_Global("*",
    function(array)
    {
        show_message_async(array);
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform a fetch action to retrieve the keys from the **global data storage**, that follow the pattern `"*"` (meaning **all**). We then provide two methods: the success method will display the array of existing keys and the failure method will show a message with the error information.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_DataStorage_Remove

This function removes data items from the user data store.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_DataStorage_Remove(key, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier key of the data|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request fails|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request succeeds

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_DataStorage_Remove("hasArrows",
    function()
    {
        show_message_async("Success!!");
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform an action to remove a key (`"hasArrows"`) from the **user data storage**. We then provide two methods that will display the success of failure of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_DataStorage_Remove_Global

This function removes data items from the global data store.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_DataStorage_Remove_Global(key, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier key of the data|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request fails|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request succeeds

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_DataStorage_Remove("gameoverCount",
    function()
    {
        show_message_async("Success!!");
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform an action to remove a key (`"gameoverCount"`) from the **global data storage**. We then provide two methods that will display the success of failure of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_DataStorage_Set

This function sets data in the user data store.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_DataStorage_Set(key, data, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier key of the data|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The data value to associate with the provided key|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request fails|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request succeeds

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_DataStorage_Set("name", "HERO",
    function()
    {
        show_message_async("Success!!");
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform an action to set a key (`"name"`) from the **user data storage** to a specific value (`"HERO"`). We then provide two methods that will display the success of failure of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_DataStorage_Set_Global

This function sets data in the global data store.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_DataStorage_Set_Global(key, data, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier key of the data|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The data value to associate with the provided key|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request fails|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request succeeds

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_DataStorage_Set_Global("gameoverCount", 2,
    function()
    {
        show_message_async("Success!!");
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform an action to set a key (`"gameoverCount"`) from the **global data storage** to a specific value (`2`). We then provide two methods that will display the success of failure of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_DataStorage_Update

This function updates user data in the data store applying a selected operation.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_DataStorage_Update(key, data, operation, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier key of the data|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The data value used by the operation|
|operation|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The operation to be performed with the provided data (see [Operations Table](#operations-table))|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request fails|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request succeeds

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_DataStorage_Update("currentLevel", 1, "add",
    function()
    {
        show_message_async("Success!!");
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform an action to update a key (`"currentLevel"`) from the **user data storage** using the `"add"` operation and passing a given amount `1`. We then provide two methods that will display the success of failure of the task.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_DataStorage_Update_Global

This function updates global data in the data store applying a selected operation.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_DataStorage_Update_Global(key, data, operation, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|key|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The identifier key of the data|
|data|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm) or [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm) or [Struct](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Structs.htm)|The data value used by the operation|
|operation|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The operation to be performed with the provided data (see [Operations Table](#operations-table))|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if the request fails|

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Triggers:**

> [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request succeeds

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_DataStorage_Update("gameoverCount", 1, "add",
    function()
    {
        show_message_async("Success!!");
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform an action to update a key (`"gameoverCount"`) from the **global data storage** using the `"add"` operation and passing a given amount `1`. We then provide two methods that will display the success of failure of the task.

<br>

<br>