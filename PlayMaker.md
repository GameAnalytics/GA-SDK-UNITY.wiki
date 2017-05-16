## PlayMaker

GameAnalytics is set up to work with PlayMaker to make it as easy as possible for you to send events using the visual PlayMaker scripting tools. At this stage you should have already gone through the regular setup of the SDK described in the Setup section of the Wiki, starting with the [Download and installation](download-and-installation) page.

### Activating the SDK for PlayMaker

You need to tell our SDK that it will be used with PlayMaker. To do so you need to toggle the SDK scripts by clicking `Window>GameAnalytics>PlayMaker>Toggle Scripts`.

![Toggle Scripts](https://s3.amazonaws.com/public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/Playmaker1.png)


> ⚠️ 
> 
> Make sure at this stage PlayMaker is already added to Unity.

### Using the SDK with PlayMaker

At this stage a new category for Actions named GameAnalytics should pop-up in the PlayMaker Actions list used for when adding an action to a state.

![Actions list](https://s3.amazonaws.com/public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/Playmaker2.png)

When using GameAnalytics actions you may notice that some of the parameters are mandatory while others can be set to none. **Follow closely our documentation about each event type ([Business](Business-Event), [Design](Design-Event), [Progression](Progression-Event), [Resource](Resource-Event) and [Error](Error-Event)) before using the actions.**

![Actions usage](https://s3.amazonaws.com/public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/Playmaker3.png)

> ℹ️ 
>
> In order to better understand how to use GameAnalytics please read our guidelines about the [implementation process](http://www.gameanalytics.com/docs/implementing-your-tracking) and how the tool reacts to custom events.


[**NEXT &nbsp;→**](Session-handling)