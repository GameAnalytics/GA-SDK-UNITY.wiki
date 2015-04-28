##Progression Events

Progression events are used to measure player progression in the game. They follow a 3 tier hierarchy structure (world, level and phase) to indicate a player's path or place.

To add a progression event call the following function:
``` C#
GameAnalytics.NewProgressionEvent (GA_Progression.GAProgressionStatus progressionStatus, string progression01, string progression02)
```
<br>

Field        | Type    | Required  | Description
------------ | ------- | --------- | -------------
progressionStatus    | enum     | yes       | Status of added progression (start, complete, fail).
progression01        | string   | yes       | 1st progression (e.g. world01).
progression02        | string   | no        | 2nd progression (e.g. level01).
progression03        | string   | no        | 3rd progression (e.g. phase01).
score                | int      | no        | The player's score.

<br>
> :information_source:  
> For more information on the progression events go [here](http://www.gameanalytics.com/docs/ga-data/) TODO.

<br><br>
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/ga_logo_github_medium.png) **Error Events**](Error Event)