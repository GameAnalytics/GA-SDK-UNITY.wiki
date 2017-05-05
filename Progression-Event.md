## Progression Events

Progression events are used to measure player progression in the game. They follow a 3 tier hierarchy structure (world, level and phase) to indicate a player's path or place.

To add a progression event call the following function:
``` C#
GameAnalytics.NewProgressionEvent(GA_Progression.GAProgressionStatus progressionStatus, string progression01, string progression02, string progression03, int score)
```
 

Field        | Type    | Required  | Description
------------ | ------- | --------- | -------------
progressionStatus    | enum     | yes       | Status of added progression (start, complete, fail).
progression01        | string   | yes       | 1st progression (e.g. world01).
progression02        | string   | no        | 2nd progression (e.g. level01).
progression03        | string   | no        | 3rd progression (e.g. phase01).
score                | int      | no        | The player's score.

> ⚠️ 
> If you do not need `progression02` or `progression03` do not make any references to these parameters when calling the method. Below you can learn from an example of progression event that uses only `progression01` and `progression02`:

``` C#
GameAnalytics.NewProgressionEvent (GAProgressionStatus.Complete, "Level", "10", score);
```


> :information_source:  
> For more information on the progression event go [here](http://www.gameanalytics.com/docs/ga-data/).

  
[**NEXT &nbsp;→**](Error-Event)