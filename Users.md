<a id="top"></a>

# **Users**

Log in, log out and log in from previously cached user data. Access user's account information to customise your game to your target audience.

## Functions

The following functions are provided for working with user and accounts:

* [GameJolt_User_FetchMe](users#gamejolt_user_fetchme)
* [GameJolt_User_FetchWithUserID](users#gamejolt_user_fetchwithuserid)
* [GameJolt_User_FetchWithUserName](users#gamejolt_user_fetchwithusername)
* [GameJolt_User_IsLogged](users#gamejolt_user_islogged)
* [GameJolt_User_LogIn](users#gamejolt_user_login)
* [GameJolt_User_LogIn_FromCache](users#gamejolt_user_login_fromcache)
* [GameJolt_User_LogOut](users#gamejolt_user_logout)

## Structs

Extra details on structs that are returned as user fetching results:

* [UserData](users#userdata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_User_FetchMe

This function fetches the logged user data (see [UserData](users#userdata)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_User_FetchMe(callback_success=undefined, callback_failed=undefined)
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
|user_data|[UserData](users#userdata)|The user data|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_User_FetchMe(
    function(_userData)
    {
        var _id = _userData.id;
        var _type = _userData.type;
        var _username = _userData.username;
        var _avatar_url = _userData.avatar_url;
        var _signed_up = _userData.signed_up;
        var _signed_up_timestamp = _userData.signed_up_timestamp;
        var _last_logged_in = _userData.last_logged_in;
        var _last_logged_in_timestamp = _userData.last_logged_in_timestamp;
        var _status = _userData.status;
        var _developer_name = _userData.developer_name;
        var _developer_website = _userData.developer_website;
        var _developer_description = _userData.developer_description;
        sprite = sprite_add(_avatar_url, 0, 0, 0, 0, 0);
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
The code above will fetch the current logged user data (see [UserData](users#userdata)) and after successfully retrieving it it starts loading the `avatar_url` of the user (using the function [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm)). If it fails, it prints an asynchronous message with the error.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_User_FetchWithUserID

This function fetches the user data of a specific user ID (see [UserData](users#userdata)).

> [!TIP]
>
>  This function is helpful for retrieving information from friends' `user_id`, [GameJolt_Friends](friends#gamejolt_friends).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_User_FetchWithUserID(user_id, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|user_id|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's user ID|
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
|user_data|[UserData](users#userdata)|The user data|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_User_FetchWithUserID(32323,
    function(_userData)
    {
        var _id = _userData.id;
        var _type = _userData.type;
        var _username = _userData.username;
        var _avatar_url = _userData.avatar_url;
        var _signed_up = _userData.signed_up;
        var _signed_up_timestamp = _userData.signed_up_timestamp;
        var _last_logged_in = _userData.last_logged_in;
        var _last_logged_in_timestamp = _userData.last_logged_in_timestamp;
        var _status = _userData.status;
        var _developer_name = _userData.developer_name;
        var _developer_website = _userData.developer_website;
        var _developer_description = _userData.developer_description;
        sprite = sprite_add(_avatar_url, 0, 0, 0, 0, 0);
    },
    function(message)
    {
        show_message_async(message);
    });
```
The code above will fetch the user data (see [UserData](users#userdata)) of a given user ID (you can get the user IDs of friends using the [GameJolt_Friends](friends#gamejolt_friends) function) and after successfully retrieving it it starts loading the `avatar_url` of the user (using the function [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm)). If it fails, it prints an asynchronous message with the error.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_User_FetchWithUserName

This function fetches the user data of a specific username (see [UserData](users#userdata)).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_User_FetchWithUserName(username, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|username|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The player's username|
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
|user_data|[UserData](users#userdata)|The user data|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_User_FetchWithUserName("gameMaster",
    function(_userData)
    {
        var _id = _userData.id;
        var _type = _userData.type;
        var _username = _userData.username;
        var _avatar_url = _userData.avatar_url;
        var _signed_up = _userData.signed_up;
        var _signed_up_timestamp = _userData.signed_up_timestamp;
        var _last_logged_in = _userData.last_logged_in;
        var _last_logged_in_timestamp = _userData.last_logged_in_timestamp;
        var _status = _userData.status;
        var _developer_name = _userData.developer_name;
        var _developer_website = _userData.developer_website;
        var _developer_description = _userData.developer_description;
        sprite = sprite_add(_avatar_url, 0, 0, 0, 0, 0);
    },
    function(message)
    {
        show_message_async(message);
    });
```
The code above will fetch the user data (see [UserData](users#userdata)) of a given `username` and, after successfully retrieving it, it starts loading the `avatar_url` of the user (using the function [sprite_add](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Sprites/Sprite_Manipulation/sprite_add.htm)). If it fails, it prints an asynchronous message with the error.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_User_IsLogged

This function checks if the user is currently logged in.

<br>

**Syntax:**

> ```gml
> GameJolt_User_IsLogged()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (GameJolt_User_IsLogged())
{
    GameJolt_User_LogOut();
}
else
{
    GameJolt_User_LogIn_FromCache();
}
```
The code sample above will check if the user is currently logged in and, if so, logs the user out (using the function [GameJolt_User_LogOut](users#gamejolt_user_logout)), otherwise it will log the user in with the information stored in the cache (using the function [GameJolt_User_LogIn_FromCache](users#gamejolt_user_login_fromcache)).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_User_LogIn

This function authenticates the user's information. This should be done before you make any calls for the user, to make sure the user's credentials (username and token) are valid.

> [!NOTE]
>
>  You can use [GameJolt_User_LogIn_FromCache](users#gamejolt_user_login_fromcache) to login with cached data over the next sessions.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_User_LogIn(user_name, game_token, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|user_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's username|
|game_token|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's token|
|callback_success|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The callback function executed when the request succeeds|
|callback_failed|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The callback function executed if the request fails|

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
GameJolt_User_LogIn(user, token,
    function()
    {
        instance_create_depth(200, 250, 0, objPlayer);
    },
    function(message)
    {
        show_message_async("Error: " + message);
    }
);
```
The code sample above will log in a user to a specific game using the game token for that game. After a successful login it creates an instance of `objPlayer` in the room (using the [instance_create_depth](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/instance_create_depth.htm) function), otherwise it will display an error message.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_User_LogIn_FromCache

This function logs in using the cached data from previous sessions (see [GameJolt_User_LogIn](users#gamejolt_user_login)).

<br>

**Syntax:**

> ```gml
> GameJolt_User_LogIn_FromCache()
> ```

<br>

 <br>

<br>

**Returns:**

> [Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)

<br>

**Example:**

```gml
if (GameJolt_User_LogIn_FromCache())
{
    instance_create_depth(200, 250, 0, objPlayer);
}
```
The code sample above will try to log in a user to a specific game using data cached from a previous session. If the login is successful, it creates an instance of `objPlayer` inside the room (using the [instance_create_depth](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Asset_Management/Instances/instance_create_depth.htm) function).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_User_LogOut

This function closes a session and clears its cache.

<br>

**Syntax:**

> ```gml
> GameJolt_User_LogOut()
> ```

<br>

 <br>

<br>

**Returns:**

> N/A

<br>

**Example:**

```gml
if (GameJolt_User_IsLogged())
{
    GameJolt_User_LogOut();
}
```
The code sample above will check if the user is currently logged in (using the [GameJolt_User_IsLogged](users#gamejolt_user_islogged) function) and, if so, it logs out the user.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# UserData

This struct contains details that describe a user.

This struct is referenced by the following functions:

* [GameJolt_User_FetchMe](users#gamejolt_user_fetchme)
* [GameJolt_User_FetchWithUserID](users#gamejolt_user_fetchwithuserid)
* [GameJolt_User_FetchWithUserName](users#gamejolt_user_fetchwithusername)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the user|
|type|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The type of user. Can be `"User"`, `"Developer"`, `"Moderator"`, or `"Administrator"`.|
|username|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's username|
|avatar_url|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The URL of the user's avatar|
|signed_up|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|How long ago the user signed up (example: `"1 year ago"`)|
|signed_up_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The timestamp (in seconds) of when the user signed up|
|last_logged_in|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|How long ago the user was last logged in. Will be `"Online Now"` if the user is currently online. (example: `"2 minutes ago"`)|
|last_logged_in_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The timestamp (in seconds) of when the user was last logged in|
|status|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|`"Active"` if the user is still a member of the site. `"Banned"` if they've been banned.|
|developer_name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's display name|
|developer_website|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's website (or an empty string `""` if not specified)|
|developer_description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The user's profile markdown description|

<br>