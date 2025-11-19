<a id="top"></a>

# **Sessions**

Track when and how long each player is active in your game. You can then view stats such as average play time per session, total time played across users, and even see how many people are playing your game in real time.

## Functions

The following functions are provided for working with sessions:

* [GameJolt_Session_Check](sessions#gamejolt_session_check)
* [GameJolt_Session_Close](sessions#gamejolt_session_close)
* [GameJolt_Session_Open](sessions#gamejolt_session_open)
* [GameJolt_Session_Ping_Active](sessions#gamejolt_session_ping_active)
* [GameJolt_Session_Ping_Idle](sessions#gamejolt_session_ping_idle)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Session_Check

This function checks to see if there is an open session for the user. Can be used to see if a particular user account is active in the game.

> [!NOTE]
>
>  This function calls [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm) when no open session exists. This behavior is different from other functions which use the callback to indicate an error state.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Session_Check(callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed when the request succeeds|
|callback_failed|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed if no session is open|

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

Triggered when no open session exists

<br>

**Example:**

```gml
GameJolt_Session_Check(
    function()
    {
        show_message_async("Session is open");
    },
    function()
    {
        GameJolt_Session_Open();
    }
);
```
The code sample above will check if there is a currently open session and if there is shows the message `"Session Connected"`, otherwise attemps to open a new session (using the method [GameJolt_Session_Open](sessions#gamejolt_session_open)).

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Session_Close

This function closes the active session.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Session_Close(callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed when the request succeeds|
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
GameJolt_Session_Close(undefined, function() { show_debug_message("Session Close Failed"); });
```
The code sample above tries to close a session and provides a debug message if the session fails to close.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Session_Open

This function opens a game session for a particular user and allows you to tell Game Jolt that a user is playing your game. You must ping the session (using the functions [GameJolt_Session_Ping_Active](sessions#gamejolt_session_ping_active) or [GameJolt_Session_Ping_Idle](sessions#gamejolt_session_ping_idle)) to keep it active and you must close it (using the [GameJolt_Session_Close](sessions#gamejolt_session_close)) when you're done with it.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Session_Open(callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed when the request succeeds|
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
GameJolt_Session_Open(
    function()
    {
        show_message_async("Session Opened!!");
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
The code sample above tries to open a new session and provides a message with the regarding its success.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Session_Ping_Active

This function pings an open session to tell the system that the session is still being used (**Active**). If the session hasn't been pinged within 120 seconds, the system will close the session and you will have to open another one. It's recommended that you ping about every 30 seconds or so to keep the system from clearing out your session.

> [!TIP]
>
>  You can also let the system know the player is idled, using [GameJolt_Session_Ping_Idle](sessions#gamejolt_session_ping_idle).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Session_Ping_Active(callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed when the request succeeds|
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
GameJolt_Session_Ping_Active(undefined,
    function(message)
    {
        show_message_async("Unable to ping");
    }
);
```
The code sample above tries to ping to the current session with an **active** user state and shows a message if unable to ping.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Session_Ping_Idle

This function pings an open session to tell the system that the session is still being used (*Idle**). If the session hasn't been pinged within 120 seconds, the system will close the session and you will have to open another one. It's recommended that you ping about every 30 seconds or so to keep the system from clearing out your session.

> [!TIP]
>
>  You can also let the system know the player is active, using [GameJolt_Session_Ping_Active](sessions#gamejolt_session_ping_active).

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Session_Ping_Idle(callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|callback_success|[Function](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Script_Functions.htm)|The callback function executed when the request succeeds|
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
GameJolt_Session_Ping_Idle(undefined,
    function(message)
    {
        show_message_async("Unable to ping");
    }
);
```
The code sample above tries to ping to the current session with an **idle** user state and shows a message if unable to ping.

<br>

<br>