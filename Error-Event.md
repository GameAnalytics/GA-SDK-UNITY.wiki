##Error Events

Used to track custom error events in the game. You can group the events by severity level and attach a message.

To add a custom error event call the following function:
``` C#
GameAnalytics.NewErrorEvent (GA_Error.GAErrorSeverity severity, string message)
```
<br>

Field        | Type    | Required  | Description
------------ | ------- | --------- | -------------
severity     | enum    | yes       | Severity of error (critical, debug, error, info, warning).
message      | string  | yes       | Error message (Optional, can be null).

<br>
> :information_source:  
> For more information on the error event go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Design Event)