# Consent

## Functions

* [AdMob_Consent_RequestInfoUpdate](#admob_consent_requestinfoupdate-updated)
* [AdMob_Consent_GetStatus](#admob_consent_getstatus)
* [AdMob_Consent_GetType](#admob_consent_gettype)
* [AdMob_Consent_IsFormAvailable](#admob_consent_isformavailable)
* [AdMob_Consent_Load](#admob_consent_load-updated)
* [AdMob_Consent_Show](#admob_consent_show)
* [AdMob_Consent_Reset](#admob_consent_reset)

<br />

---

## AdMob_Consent_RequestInfoUpdate [UPDATED]

Allows to set the mode of the consent request being used. This function allows you to debug different regions and EEA and NON-EEA and should be passed in as a 'AdMob_Consent_Mode_*' constant. This function should be called before [AdMob_Consent_GetStatus](#admob_consent_getstatus) and [AdMob_Consent_GetType](#admob_consent_gettype) in order to get the correct output from both functions.

**Syntax:**

```gml
AdMob_Consent_RequestInfoUpdate(testing)
```

|Argument|Type|Description|
|---|---|---|
|testing|[Consent Mode](Constants#consent-mode)|The consent mode to use|

**Returns:**

> N/A

**Triggers:**

> [Social Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

**<If succeeds\>**
|Key|Type|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string "AdMob_Consent_OnRequestInfoUpdated"|

**<If fails\>**

|Key|Type|Description|
|---|---|---|
|type|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The string "AdMob_Consent_OnRequestInfoUpdateFailed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure|
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

## AdMob_Consent_GetStatus

Returns a constant representing the current status of the GDPR consent.

**Syntax:**

```gml
AdMob_Consent_GetStatus()
``` 

**Returns:**

> [Consent status](Constants#consent-status) The current status of the GDPR consent for this application.

**Notes:**

> If the status equals 'AdMob_Consent_Status_REQUIRED' then we need to ask the user for GDPR consent.

**Replaces:**

```gml
GoogleMobileAds_ConsentUserInEEA()
```

and adds extra functionality.

## AdMob_Consent_GetType

Returns the answer given by the user to a previous GDPR consent request.

**Syntax:**

```gml
AdMob_Consent_GetType()
```

**Returns:**

> [Consent Type](Constants#consent-type) The constant representing the answer given by the user to the GDPR consent.

## AdMob_Consent_IsFormAvailable

Checks whether or not the GDPR consent form is available on this device.

**Syntax:**

```gml
AdMob_Consent_IsFormAvailable()
```

**Returns:**

> [Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)

## AdMob_Consent_Load [UPDATED]

Loads the consent form into memory so it can be displayed to the user. If you do not call this function before trying to show the GDPR consent, nothing will be shown.

**Syntax:**

```gml
AdMob_Consent_Load()
```

**Returns:**

> N/A

**Triggers:**

> [Social Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)

**<if succeeds\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|"AdMob_Consent_OnLoaded"|

**<if fails\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the string "AdMob_Consent_OnLoadFailed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure|
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

## AdMob_Consent_Show

Shows the consent form to the user. If you do not call the [AdMob_Consent_Load](AdMob_Consent_Load) function before trying to show the GDPR consent, nothing will be shown.

**Syntax:**

```gml
AdMob_Consent_Show()
```

**Returns:**

> N/A

**Triggers:**

> [Social Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm) 

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the string "AdMob_Consent_OnShown"|

**Replaces:**

```gml
GoogleMobileAds_ConsentFormShow(privacyPolicyURL, personalisedAds, noPersonalisedAds, adFree)
```

## AdMob_Consent_Reset

This function resets the consent status flag.

**Syntax:**

```gml
AdMob_Consent_Reset()
```

**Returns:**

> N/A
