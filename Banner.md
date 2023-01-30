# Banner Functions

## Functions

* [AdMob_Banner_Init](#admob_banner_init)
* [AdMob_Banner_Create](#admob_banner_create-updated)
* [AdMob_Banner_Move](#admob_banner_move)
* [AdMob_Banner_Remove](#admob_banner_remove)
* [AdMob_Banner_Show](#admob_banner_show)
* [AdMob_Banner_Hide](#admob_banner_hide)
* [AdMob_Banner_GetWidth](#admob_banner_getwidth)
* [AdMob_Banner_GetHeight](#admob_banner_getheight)

<br />

---

## AdMob_Banner_Init

This is a required initialization if you want to use banner ads. Allows to set up the unique string id for banner ads.

**Syntax:**

```gml
AdMob_Banner_Init(banner_id)
```

|Argument|Type|Description|
|---|---|---|
|banner_id|[String](https://manual.yoyogames.com/GameMaker_Language/GML_Reference/Strings/Strings.htm)|The unique id of the banner ad block.|

**Returns:**

```gml
N/A
```

## AdMob_Banner_Create [UPDATED]

**Syntax:**

```gml
AdMob_Banner_Create(banner_type, bottom)
```

|Argument|Type|Description|
|---|---|---|
|banner_type|[Banner Type](Constants#banner-type)|The type of the banner to be displayed.|
|bottom|[Boolean](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|Whether the banner should be placed at the bottom of the display.|

**Returns:**

> N/A

**Triggers:**

> [Social Async Event](https://manual.yoyogames.com/The_Asset_Editors/Object_Properties/Async_Events/Social.htm)


**<if succeeds\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the string "AdMob_Banner_OnLoaded"|

**<if fails\>**

|Key|Type|Description|
|---|---|---|
|type|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the string "AdMob_Banner_OnLoadFailed"|
|errorCode|[int](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error code responsible for the failure|
|errorMessage|[string](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm)|the error message of the error code|

**Replaces:**

```gml
GoogleMobileAds_AddBanner(bannerAdId, sizeType)
```

## AdMob_Banner_Move

This function can be used to move a banner that has been previously added. You supply a boolean that will determine if the banner should be placed at the bottom or at the top of the display.

**Syntax:**

```gml
AdMob_Banner_Move(bottom)
```

|Argument|Type|Description|
|---|---|---|
|bottom|Boolean|Whether the banner should be placed at the bottom of the display.|

**Returns:**

> N/A

**Notes:**

> No positional (x, y) information can be set.

**Replaces:**

```gml
GoogleMobileAds_MoveBanner(display_x, display_y)
```

## AdMob_Banner_Remove

This function will remove the currently active banner from the app. If you call this function then want to show ads again, you must call the [AdMob_Banner_Create](AdMob_Banner_Create) function first to add a new banner to the display.

**Syntax:**

```gml
AdMob_Banner_Remove()
```

**Returns:**

> N/A

**Replaces:**

```gml
GoogleMobileAds_RemoveBanner()
```

## AdMob_Banner_Show

This function can be used to show the currently active, but hidden, banner ad block. When called, the banner will be shown to the user again and will be able to receive input. You can hide the banner again at any time using the [AdMob_Banner_Hide](AdMob_Banner_Hide) function.

**Syntax:**

```gml
AdMob_Banner_Show()
```

**Returns:**

> N/A

**Replaces:**

```gml
GoogleMobileAds_ShowBanner()
```

## AdMob_Banner_Hide

This function can be used to hide the currently active banner ad block. When called, the banner will be removed from the user’s view and will no longer receive input. You can show the banner again at any time using the [AdMob_Banner_Show](AdMob_Banner_Show) function.

**Syntax:**

```gml
AdMob_Banner_Hide()
```

**Replaces:**

```gml
GoogleMobileAds_HideBanner()
```

## AdMob_Banner_GetWidth

This function can be used to get the width of the currently loaded banner ad block. The value returned is in pixels.

**Syntax:**

```gml
AdMob_Banner_GetWidth()
```

**Notes:**

> This function returns the width in screen pixels, it’s up to the developer to convert the value to the correct scale according to the render target being used.

**Returns:**

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) The width of the ad.

**Replaces:**

```gml
GoogleMobileAds_BannerGetWidth()
```

## AdMob_Banner_GetHeight

This function can be used to get the height of the currently loaded banner ad block. The value returned is in pixels.

**Syntax:**

```gml
AdMob_Banner_GetHeight()
```

**Notes:**

> This function returns the height in screen pixels, it’s up to the developer to convert the value to the correct scale according to the render target being used.

**Returns:**

> [Real](https://manual.yoyogames.com/GameMaker_Language/GML_Overview/Data_Types.htm) The height of the ad.

