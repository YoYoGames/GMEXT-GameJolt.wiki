# Interstitial Functions

## Functions

* [AdMob_Interstitial_Init](#admob_interstitial_init)
* [AdMob_Interstitial_Load](#admob_interstitial_load-updated)
* [AdMob_Interstitial_IsLoaded](#admob_interstitial_isloaded)
* [AdMob_Interstitial_Show](#admob_interstitial_show-updated)

<br />

---

## AdMob_Interstitial_Init

This is a required initialization if you want to use interstitial ads. Allows you to set up the unique string id for interstitial ads.

**Syntax:**

```gml
AdMob_Interstitial_Init(interstitial_id)
```

|Argument|Type|Description|
|---|---|---|
|interstitial_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique id of the interstitial ad block.|

**Returns:**

> N/A

## AdMob_Interstitial_Load [UPDATED]

This function should be called when you want to load an interstitial ad. Calling it will send a request to the ad server to provide an interstitial ad, which will then be loaded into the app for display. This function does not show the ad, just stores it in memory ready for being shown. If you do not call this function before trying to show an ad, nothing will be shown. Note that you can check whether an interstitial is loaded or not using the function [AdMob_Interstitial_IsLoaded](AdMob_Interstitial_IsLoaded).

**Syntax:**

```gml
AdMob_Interstitial_Load()
```

**Returns:**

> N/A

**Triggers:**

> [Social Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

**<if succeeds\>**

|Key|Type|Description|
|---|---|---|
|type||"AdMob_Interstitial_OnLoaded"|

**<if fails\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_Interstitial_OnLoadFailed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure\
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error message of the error code

**Replaces:**

```gml
GoogleMobileAds_LoadInterstitial()
```

## AdMob_Interstitial_IsLoaded

This function will return whether or not the interstitial ad is loaded.

**Syntax:**

```gml
AdMob_Interstitial_IsLoaded()
```

**Returns:**

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) 1 if ad is loaded; 0 if ad is not loaded

**Replaces:**

```gml
GoogleMobileAds_InterstitialStatus()
```

## AdMob_Interstitial_Show [UPDATED]

This function will show the interstitial ad, if one is available and loaded. You can check whether an ad is available using the function [AdMob_Interstitial_IsLoaded](AdMob_Interstitial_IsLoaded). Note that while an interstitial is being shown, your app will be put into the background and will effectively be “paused”.

**Syntax:**

```gml
AdMob_Interstitial_Show()
```

**Returns:**

> N/A

**Triggers:**

> [Social Async Event](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

**<if succeeds\>**

|Key|Type|Description|
|---|---|---|
|type|"AdMob_Interstitial_OnFullyShown"|

**<if fails\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"AdMob_Interstitial_OnShowFailed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure|
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error message of the error code|

Upon being dismissed another event is triggered:

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_Interstitial_OnDismissed"|

**Replaces:**

```gml
GoogleMobileAds_ShowInterstitial()
```

