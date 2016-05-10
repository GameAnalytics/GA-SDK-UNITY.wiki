##Design Events

Used to track any type of design event that you want to measure i.e. GUI elements or tutorial steps. Custom dimensions are not supported for design events.

To add a design event call the following function:
``` C#
GameAnalytics.NewDesignEvent (string eventName, float eventValue)
```
<br>

Field        | Type       | Required  | Description
------------ | ---------- | --------- | -------------
eventName    | string     | yes       | The event string can have 1 to 5 parts. The parts are separated by ':' with a max length of 64 each.  <br>e.g. "world1:kill:robot:laser").
eventValue   | float      | no        | Number value of event.

<br>
> :information_source:  
> For more information on the design event go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Set Custom Dimension)