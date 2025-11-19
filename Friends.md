<a id="top"></a>

# **Friends**

Because playing with friends is even better and thrilling. List all user's friends and create an healthy competition environment to keep them all engaged.

## Functions

The following function is provided for fetching friends:

* [GameJolt_Friends](friends#gamejolt_friends)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Friends

This function queries an array of `user_id`s representing the user's friends (further information can be queried using the [GameJolt_User_FetchWithUserID](users#gamejolt_user_fetchwithuserid)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Friends(callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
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
|user_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|An array of `user_id`s|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_Friends(
    function(array)
    {
        // If the array has at least one entry
        if (array_length(array) > 1)
        {
            GameJolt_User_FetchWithUserID(array[0], function(data) {
                show_message_async(data);
            })
        }
    }
);
```
In the code sample above we perform an action to retrieve an array with the `user_id`s of all the logged user friends. We then provide a method that will fetch the user information for the first user ID in the returned array (using the [GameJolt_User_FetchWithUserID](users#gamejolt_user_fetchwithuserid) function), printing out the result when finished.

<br>

<br>