<a id="top"></a>

# **Time**

Never miss the beat with a simple query to the server for precise time information.

## Functions

The following function is provided for working with time:

* [GameJolt_Time](time#gamejolt_time)

## Structs

Extra details on structs that are returned as time fetching results:

* [TimeData](time#timedata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Time

This function queries the time of the Game Jolt server.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Time(callback_success=undefined, callback_failed=undefined)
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
|time_data|[TimeData](time#timedata)|An array holding time data|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_Time(function(timeData)
    {
        var _timestamp = timeData.timestamp;
        var _timezone = timeData.timezone;
        var _year = timeData.year;
        var _month = timeData.month;
        var _day = timeData.day;
        var _hour = timeData.hour;
        var _minute = timeData.minute;
        var _second = timeData.second;

        if (timeData.hour > 0 && timeDate.hour < 3)
        {
            show_debug_message("It's too late, time to go to sleep!");
        }
    }
);
```
The code sample above queries the time for the Game Jolt server and if it is too late show a sleeping message.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# TimeData

This struct contains details that describe the current time.

This struct is referenced by the following functions:

* [GameJolt_Time](time#gamejolt_time)

<br>

|Member|Type|Description|
|----|----|----|
|timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The UNIX time stamp (in seconds) representing the server's time|
|timezone|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The timezone of the server (example: `"America/New_York"`)|
|year|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current year|
|month|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The current month|
|day|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The day of the month|
|hour|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The hour of the day|
|minute|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The minute of the hour|
|second|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The seconds of the minute|

<br>