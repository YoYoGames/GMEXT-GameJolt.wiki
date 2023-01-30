# Rewarded Video Functions

## Functions

* [AdMob_RewardedVideo_Init](#admob_rewardedvideo_init)
* [AdMob_RewardedVideo_Load](#admob_rewardedvideo_load-updated)
* [AdMob_RewardedVideo_IsLoaded](#admob_rewardedvideo_isloaded)
* [AdMob_RewardedVideo_Show](#admob_rewardedvideo_show-updated)

<br />

---

## AdMob_RewardedVideo_Init

This is a required initialization if you want to use rewarded video ads. Allows you to set up the unique string id for rewarded videos ads.

**Syntax:**

```gml
AdMob_RewardedVideo_Init(rewarded_id)
```

|Argument|Type|Description|
|---|---|---|
|rewarded_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|The unique id of the rewarded video ad block.|

**Returns:**

> N/A

## AdMob_RewardedVideo_Load [UPDATED]

This function should be called when you want to load a rewarded video ad. Calling it will send a request to the ad server to provide a rewarded ad, which will then be loaded into the app for display. This function does not show the ad, just stores it in memory ready for showing. If you do not call this function before trying to show an ad, nothing will be shown. Note that you can check whether a rewarded video is loaded or not using the function [AdMob_RewardedVideo_IsLoaded](AdMob_RewardedVideo_IsLoaded).

**Syntax:**

```gml
AdMob_RewardedVideo_Load()
```

**Returns:**

> N/A

**Triggers:**

> [Social Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

**<if succeeds\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_RewardedVideo_OnLoaded"|

**<if fails\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_RewardedVideo_OnLoadFailed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure|
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code

**Replaces:**

```gml
GoogleMobileAds_LoadRewardedVideo(reward_id);
```

## AdMob_RewardedVideo_IsLoaded

This function will return whether the rewarded video ad has been loaded or not.

**Syntax:**

```gml
AdMob_RewardedVideo_IsLoaded()
```

**Returns:**

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) 1 if ad is loaded; 0 if ad is not loaded

**Replaces:**

```gml
GoogleMobileAds_RewardedVideoStatus()
```

## AdMob_RewardedVideo_Show [UPDATED]

This function will show the rewarded video ad, if one is available and loaded. You can check whether an ad has previously been loaded  using the function [AdMob_RewardedVideo_IsLoaded](AdMob_RewardedVideo_IsLoaded). Note that while a rewarded video ad is being shown, your app will be put into the background and will effectively be “paused”.

**Syntax:**

```gml
AdMob_RewardedVideo_Show()
```

**Returns:**

> N/A

**Triggers:**

> [Social Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

**<if succeeds\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"AdMob_RewardedVideo_OnFullyShown"|

**<if fails\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|"AdMob_RewardedVideo_OnShowFailed"|

Upon being **dismissed** another event is triggered:

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_RewardedVideo_OnDismissed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure|
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

**<if reward time reached\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|the string "AdMob_RewardedVideo_OnReward"|

**Replaces:**

```gml
GoogleMobileAds_ShowRewardedVideo()
```
