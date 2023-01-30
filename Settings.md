# Settings Functions

## Functions

* [AdMob_Settings_SetMuted](#admob_settings_setmuted)
* [AdMob_Settings_SetVolume](#admob_settings_setvolume)

<br />

---

## AdMob_Settings_SetMuted

This method provides control over muting the sound when playing rewarded video ads. This method will trigger a reload of the current Interstitial and RewardedVideo ads.

**Syntax:**

```gml
AdMob_Settings_SetMuted(enable)
```

|Argument|Type|Description|
|---|---|---|
|enable|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|true →  on; false → off|

**Returns:**

> N/A

## AdMob_Settings_SetVolume

This method provides control over the sound’s loudness when playing rewarded video ads. This method will trigger a reload of the current Interstitial and RewardedVideo ads.

**Syntax:**

```gml
AdMob_Settings_SetVolume(amount)
```

|Argument|Type|Description|
|---|---|---|
|amount|[Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) [0-1]|The amount to set the volume to.|

**Returns:**

> N/A