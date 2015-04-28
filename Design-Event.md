##Design Events

Used to track any type of design event that you want to measure i.e. GUI elements or tutorial steps. Custom dimensions are not supported for design events.

To add a design event call the following function:
``` C#
GameAnalytics.NewDesignEvent (string eventName, float eventValue)
```
<br>

Field        | Type       | Required  | Description
------------ | ---------- | --------- | -------------
eventName    | string     | yes       | String can consist of 1 to 5 segments. Segments are seperated by ':' and segments can have a max length of 16. (e.g. segment1:anotherSegment:gold).
eventValue   | float      | no        | Number value of event.

<br>
> :information_source:  
> For more information on the design event go [here](http://www.gameanalytics.com/docs/ga-data/) TODO.

<br><br>
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/ga_logo_github_medium.png) **Set Custom Dimension**](Set Custom Dimension)