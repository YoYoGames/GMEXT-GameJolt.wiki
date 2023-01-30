# Targeting

## Functions

* [AdMob_Targeting_COPPA](#admob_targeting_coppa)
* [AdMob_Targeting_UnderAge](#admob_targeting_underage)
* [AdMob_Targeting_MaxAdContentRating](#admob_targeting_maxadcontentrating)

<br />

---

## AdMob_Targeting_COPPA

Toggles on/off ads for children. This function should be called BEFORE calling [AdMob_Initialize](AdMob_Initialize).

**Syntax:**

```gml
AdMob_Targeting_COPPA(enable)
```

|Argument|Type|Description|
|---|---|---|
|enable|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|true →  on; false → off; (default: false)|

**Returns:**

> N/A

## AdMob_Targeting_UnderAge

Toggles on/off ads for under aged users. This function should be called BEFORE calling [AdMob_Initialize](AdMob_Initialize).

**Syntax:**

```gml
AdMob_Targeting_UnderAge(enable)
```

|Argument|Type|Description|
|---|---|---|
|enable|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|true →  on; false → off; (default: false)|

**Returns:**

> N/A

## AdMob_Targeting_MaxAdContentRating

Allows for setting the maximum content rating of the ads to be displayed. This function should be called BEFORE calling [AdMob_Initialize](AdMob_Initialize).

**Syntax:**

```gml
AdMob_Targeting_MaxAdContentRating(maxRating)
```

|Argument|Type|Description|
|---|---|---|
|maxRating|[Content Rating](Constants#content-rating)|The content rating setting to use (default: AdMob_ContentRating_GENERAL)|

**Returns:**

> N/A
