##Resource Events

Resources events are used to track your in-game economy. From setting up the event you will be able to see three types of events in the tool. Flow, the total balance from currency spent and rewarded. Sink is all currency spent on items, and lastly source, being all currency rewarded in game.

To add a resource event call the following function:
``` C#
GameAnalytics.NewResourceEvent (GA_Resource.GAResourceFlowType flowType, string currency, float amount, string itemType, string itemId)
```
<br>

Field        | Type    | Required  | Description
------------ | ------- | --------- | -------------
flowType     | enum    | yes       | Add (source) or substract (sink) resource.
currency     | string  | yes       | One of the available currencies set in GA_Settings (Setup tab).
amount       | float   | yes       | Amount sourced or sinked.
itemType     | string  | yes       | One of the available currencies set in GA_Settings (Setup tab).
itemId       | string  | yes       | Item id (string max length=16)

<br>
> :warning:<br>
> Be carefull to **not** call the resource event too often ! <br>
> <br>
> In a game where the user collect coins fairly fast you should **not** call a Source event on each pickup. Instead you should count the coins and send a single Source event when the user either completes or fails the level.

<br>
> :information_source:  
> For more information on the resource event go [here](http://www.gameanalytics.com/docs/ga-data/) TODO!.

<br><br>
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/ga_logo_github_medium.png) **Progression Events**](Progression Event)