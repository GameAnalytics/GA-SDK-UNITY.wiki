## Resource Events

Resources events are used to track your in-game economy. From setting up the event you will be able to see three types of events in the tool. Flow, the total balance from currency spent and rewarded. Sink is all currency spent on items, and lastly source, being all currency rewarded in game.

To add a resource event call the following function:
``` C#
GameAnalytics.NewResourceEvent (GA_Resource.GAResourceFlowType flowType, string currency, float amount, string itemType, string itemId)
```
 

Field        | Type    | Required  | Description
------------ | ------- | --------- | -------------
flowType     | enum    | yes       | Add (source) or substract (sink) resource.
currency     | string  | yes       | ⚠️  One of the available currencies set in the Settings object under Assets/Resources/GameAnalytics.This string can only contain [A-Za-z] characters.
amount       | float   | yes       | Amount sourced or sinked.
itemType     | string  | yes       | ⚠️  One of the available item types set in the Settings object under Assets/Resources/GameAnalytics.
itemId       | string  | yes       | Item id (string max length=32)

 
> :warning: 
> Be careful to **not** call the resource event too often !  
>  
> In a game where the user collect coins fairly fast you should **not** call a Source event on each pickup. Instead you should count the coins and send a single Source event when the user either completes or fails the level.

 
> :information_source:  
> For more information on the resource event go [here](http://www.gameanalytics.com/docs/ga-data/).

  
[**NEXT &nbsp;→**](Progression-Event)