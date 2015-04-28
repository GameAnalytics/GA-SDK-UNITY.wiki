##Set Custom Dimension

Sets one of three custom dimensions. The value used must be defined in the Setup tab of Settings.

To set a custom dimension call one of the functions below.<br>

Custom Dimension 1:
``` C#
GameAnalytics.SetCustomDimension01 (string customDimension)
```
Custom Dimension 2:
``` C#
GameAnalytics.SetCustomDimension02 (string customDimension)
```
Custom Dimension 3:
``` C#
GameAnalytics.SetCustomDimension03 (string customDimension)
```
<br>

Field            | Type    | Required  | Description
---------------- | ------- | --------- | -------------
customDimension  | string  | yes       | One of the available dimension values set in Settings (Setup tab). Will persist cross session. Set to null to remove again.

<br>
> :information_source: <br>
> Read more about custom dimensions [here](http://www.gameanalytics.com/docs/custom-dimensions).


<br><br>
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/ga_logo_github_medium.png) **Set Facebook Id**](Set Facebook Id)