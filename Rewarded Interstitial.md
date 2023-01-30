# Rewarded Interstitial Functions

## Functions

* [AdMob_RewardedInterstitial_Init](#admob_rewardedinterstitial_init)
* [AdMob_RewardedInterstitial_Load](#admob_rewardedinterstitial_load-updated)
* [AdMob_RewardedInterstitial_IsLoaded](#admob_rewardedinterstitial_isloaded)
* [AdMob_RewardedInterstitial_Show](#admob_rewardedinterstitial_show-updated)

<br />

---

## AdMob_RewardedInterstitial_Init

This is a required initialization if you want to use rewarded interstitial ads. Allows you to set up the unique string id for rewarded interstitial ads.

**Syntax:**

```gml
AdMob_RewardedInterstitial_Init(ad_id)
```

|Argument|Type|Description|
|---|---|---|
|ad_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique id of the rewarded interstitial ad block.|

**Returns:**

> N/A

## AdMob_RewardedInterstitial_Load [UPDATED]

This function should be called when you want to load a rewarded interstitial ad. Calling it will send a request to the ad server to provide a rewarded ad, which will then be loaded into the app for display. This function does not show the ad, just stores it in memory ready for showing. If you do not call this function before trying to show an ad, nothing will be shown. Note that you can check whether a rewarded interstitial is loaded or not using the function  [AdMob_RewardedInterstitial_IsLoaded](AdMob_RewardedInterstitial_IsLoaded).

**Syntax:**

```gml
AdMob_RewardedInterstitial_Load()
```

**Returns:**

> N/A

**Triggers:**

> [Social Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

**<if succeeds\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the string "AdMob_RewardedVideo_OnLoaded"|

**<if fails\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string"AdMob_RewardedVideo_OnLoadFailed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure|
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the error message of the error code|

## AdMob_RewardedInterstitial_IsLoaded

This function will return whether the rewarded interstitial ad has been loaded or not.

**Syntax:**

```gml
AdMob_RewardedInterstitial_IsLoaded()
```

**Returns:**

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) 1 if ad is loaded; 0 if ad is not loaded

## AdMob_RewardedInterstitial_Show [UPDATED]

This function will show the rewarded video ad, if one is available and loaded. You can check whether an ad has previously been loaded  using the function [AdMob_RewardedInterstitial_IsLoaded](AdMob_RewardedInterstitial_IsLoaded). Note that while a rewarded interstitial ad is being shown, your app will be put into the background and will effectively be “paused”.

**Syntax:**

```gml
AdMob_RewardedInterstitial_Show()
```

**Returns:**

> N/A

**Triggers:**

> Social Async Event

**<if succeeds\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_RewardedInterstitial_OnFullyShown"|

**<if fails\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_RewardedInterstitial_OnShowFailed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure|
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

Upon being **dismissed** another event is triggered:

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_RewardedInterstitial_OnDismissed"|

**<if reward time reached\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"AdMob_RewardedInterstitial_OnReward"|
