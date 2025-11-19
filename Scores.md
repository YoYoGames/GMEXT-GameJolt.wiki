<a id="top"></a>

# **Scores**

Implement leaderboards in your game to allow anyone to battle it out for the top spots. You create the leaderboards, you control the scoring. You can even allow guests to score without a Game Jolt account.

## Functions

The following functions are provided for working with scores and leaderboards:

* [GameJolt_Scores_Add](scores#gamejolt_scores_add)
* [GameJolt_Scores_Add_Guest](scores#gamejolt_scores_add_guest)
* [GameJolt_Scores_Fetch](scores#gamejolt_scores_fetch)
* [GameJolt_Scores_Fetch_BetterThan](scores#gamejolt_scores_fetch_betterthan)
* [GameJolt_Scores_Fetch_Guest](scores#gamejolt_scores_fetch_guest)
* [GameJolt_Scores_Fetch_Me](scores#gamejolt_scores_fetch_me)
* [GameJolt_Scores_Fetch_WorseThan](scores#gamejolt_scores_fetch_worsethan)
* [GameJolt_Scores_Rank](scores#gamejolt_scores_rank)
* [GameJolt_Scores_Tables](scores#gamejolt_scores_tables)

## Structs

Extra details on structs that are returned as score fetching results:

* [ScoreData](scores#scoredata)
* [TableData](scores#tabledata)

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Scores_Add

This function adds a score representing the logged user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Scores_Add(table_id, score, sort, extra_data, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|table_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the score table to submit to.|
|score|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This is a string value associated with the score.|
|sort|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This is a numerical sorting value associated with the score. All sorting will be based on this number.|
|extra_data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|If there's any extra data you would like to store as a string, you can use this variable.|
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
GameJolt_Scores_Add(668889,"Points: " + string(points), points, "this is some metadata",
    function()
    {
        show_message_async("Score submitted successfully!");
    }
);
```
The code above will submit a score value for the current logged user to a given `table_id`, and print a success message if it succeeds.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Scores_Add_Guest

This function adds a score representing a guest user.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Scores_Add_Guest(guest, table_id, score, sort, extra_data, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|guest|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The guest's name.|
|table_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the score table to submit to.|
|score|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|This is a string value associated with the score.|
|sort|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This is a numerical sorting value associated with the score. All sorting will be based on this number.|
|extra_data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|If there's any extra data you would like to store as a string, you can use this variable.|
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
GameJolt_Scores_Add_Guest("guestName123", 668889, "Points: " + string(points), points, "this is some metadata",
    function()
    {
        show_message_async("Score submitted successfully!");
    }
);
```
The code above will submit a score value for a guest user (`"guestName123"`) to a given `table_id`, and print a success message if it succeeds.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Scores_Fetch

This function fetches scores from a score table.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Scores_Fetch(table_id, limit, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|table_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the score table to submit to|
|limit|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of scores you'd like to return|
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
|score_data|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [ScoreData](scores#scoredata)|an array holding score data|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_Scores_Fetch(668889, 10, function(scoresArray) {

    var _scoreData = scoresArray[0];

    var _score = _scoreData.score;
    var _sort = _scoreData.sort;
    var _extra_data = _scoreData.extra_data;
    var _user = _scoreData.user;
    var _user_id = _scoreData.user_id;
    var _guest = _scoreData.guest;
    var _stored = _scoreData.stored;
    var _stored_timestamp = _scoreData.stored_timestamp;
});
```
The code above will fetch a total of `10` scores from a given `table_id` and on success collect all the data that is presented from the first entry in the returned array.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Scores_Fetch_BetterThan

This function fetches score from a score table, that are better than a given value.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Scores_Fetch_BetterThan(table_id, better_than, limit, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|table_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the score table to submit to|
|better_than|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Fetch only scores better than this score sort value|
|limit|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of scores you'd like to return|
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
|score_data|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [ScoreData](scores#scoredata)|an array holding score data|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_Scores_Fetch_BetterThan(668889, 10, 9999, function(scoresArray) {

    var _scoreData = scoresArray[0];

    var _score = _scoreData.score;
    var _sort = _scoreData.sort;
    var _extra_data = _scoreData.extra_data;
    var _user = _scoreData.user;
    var _user_id = _scoreData.user_id;
    var _guest = _scoreData.guest;
    var _stored = _scoreData.stored;
    var _stored_timestamp = _scoreData.stored_timestamp;
});
```
The code above will fetch a total of `10` scores from a given `table_id` that are better than the value `9999` and on success collect all the data that is presented from the first entry in the returned array.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Scores_Fetch_Guest

This function fetches the score of guest user from a score table.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Scores_Fetch_Guest(table_id, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|table_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the score table|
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
|score_data|[ScoreData](scores#scoredata)|a struct holding score data|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_Scores_Fetch_Guest(668889, "guestName123", function(scoreData) {

    var _score = scoreData.score;
    var _sort = scoreData.sort;
    var _extra_data = scoreData.extra_data;
    var _user = scoreData.user;
    var _user_id = scoreData.user_id;
    var _guest = scoreData.guest;
    var _stored = scoreData.stored;
    var _stored_timestamp = scoreData.stored_timestamp;
});
```
The code above will fetch a [ScoreData](scores#scoredata) struct from the given `table_id` that is associated with the guest `"guestName123"` and on success collect all the data that is presented in the struct.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Scores_Fetch_Me

This function fetches the score of the current user from a score table.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Scores_Fetch_Me(table_id, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|table_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the score table|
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
|score_data|[ScoreData](scores#scoredata)|a struct holding score data|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_Scores_Fetch_Guest(668889, function(scoreData) {
    var _score = scoreData.score;
    var _sort = scoreData.sort;
    var _extra_data = scoreData.extra_data;
    var _user = scoreData.user;
    var _user_id = scoreData.user_id;
    var _guest = scoreData.guest;
    var _stored = scoreData.stored;
    var _stored_timestamp = scoreData.stored_timestamp;
});
```
The code above will fetch a [ScoreData](scores#scoredata) struct from the given `table_id` that is associated with the currently logged user and on success collect all the data that is presented in the struct.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Scores_Fetch_WorseThan

This function fetches score from a score table, that are worse than a given value.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Scores_Fetch_WorseThan(table_id, worse_than, limit, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|table_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the score table to submit to|
|worse_than|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Fetch only scores worse than this score sort value|
|limit|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The number of scores you'd like to return|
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
|score_data|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [ScoreData](scores#scoredata)|an array holding score data|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_Scores_Fetch_WorseThan(668889, 10, 10, function(scoresArray) {

    var _scoreData = scoresArray[0];

    var _score = _scoreData.score;
    var _sort = _scoreData.sort;
    var _extra_data = _scoreData.extra_data;
    var _user = _scoreData.user;
    var _user_id = _scoreData.user_id;
    var _guest = _scoreData.guest;
    var _stored = _scoreData.stored;
    var _stored_timestamp = _scoreData.stored_timestamp;
});
```
The code above will fetch a total of `10` scores from a given `table_id` that are worse than the value `10` and on success collect all the data that is presented from the first entry in the returned array.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Scores_Rank

This functions gets a rank for a specific score.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Scores_Rank(table_id, sort, callback_success=undefined, callback_failed=undefined)
> ```

|Argument|Type|Description|
|----|----|----|
|table_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the score table to submit to|
|sort|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|This is a numerical sorting value associated with the score. All sorting will be based on this number.|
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
|rank|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The rank value|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_Scores_Rank(668889, 100,
    function(rank) {
        show_message_async(rank)
    }
);
```
The code above will query the rank on the current logged user on the given `table_id` and show it to the user.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# GameJolt_Scores_Tables

This function fetches a list of score tables.

This function operates asynchronously, which means that it does not immediately return the requested result. Instead, upon completion of the task, it will trigger the [Success Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm), or [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm).

<br>

**Syntax:**

> ```gml
> GameJolt_Scores_Tables(callback_success=undefined, callback_failed=undefined)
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
|table_ids|[Array](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Arrays.htm) of [TableData](scores#tabledata)|An array of structs holding the table data|

<br>

> [Failure Callback](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Method_Variables.htm)

Triggered when the request fails

|Key|Type|Description|
|----|----|----|
|error_message|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The error message|

<br>

**Example:**

```gml
GameJolt_Scores_Tables(function(array)
    {
        show_message_async(array);
    },
    function(message)
    {
        show_message_async(message);
    }
);
```
In the code sample above we perform a fetch action to retrieve all the score `table_id`s associated with this game. We then provide two methods: the success method will display the array of existing table IDs and the failure method will show a message with the error information.

<br>

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# ScoreData

This struct contains details that describe a score.

This struct is referenced by the following functions:

* [GameJolt_Scores_Fetch](scores#gamejolt_scores_fetch)
* [GameJolt_Scores_Fetch_BetterThan](scores#gamejolt_scores_fetch_betterthan)
* [GameJolt_Scores_Fetch_Guest](scores#gamejolt_scores_fetch_guest)
* [GameJolt_Scores_Fetch_Me](scores#gamejolt_scores_fetch_me)
* [GameJolt_Scores_Fetch_WorseThan](scores#gamejolt_scores_fetch_worsethan)

<br>

|Member|Type|Description|
|----|----|----|
|score|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The score string (example: `"234 Coins"`)|
|sort|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The score's numerical sort value.|
|extra_data|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Any extra data associated with the score (example: `"Level 2"`)|
|user|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|If this is a user score, this is the display name for the user.|
|user_id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|If this is a user score, this is the user's ID.|
|guest|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|If this is a guest score, this is the guest's submitted name.|
|stored|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|Returns when the score was logged by the user (example: `"1 week ago"`)|
|stored_timestamp|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Returns the timestamp (in seconds) of when the score was logged by the user.|

<br>

---

<p align="right"><a href="#top">Back To Top</a></p>

# TableData

This struct contains details that describe a table.

This struct is referenced by the following functions:

* [GameJolt_Scores_Tables](scores#gamejolt_scores_tables)

<br>

|Member|Type|Description|
|----|----|----|
|id|[Real](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|The ID of the score table.|
|name|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The developer-defined name of the score table.|
|description|[String](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The developer-defined description of the score table.|
|primary|[Boolean](https://manual.gamemaker.io/monthly/en/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether or not this is the default score table. Scores are submitted to the primary table by default.|

<br>