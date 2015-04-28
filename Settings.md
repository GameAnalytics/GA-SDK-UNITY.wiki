##Settings  
This section will describe all the settings available in the SDK. To access these settings you need to locate and select **Settings**. Settings can be found under Resources/GameAnalytics, or by going to the **Window/GameAnalytics/Select Settings** menu.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/select_settings.png)

<br>
##Account
On the account tab you can **sign up** or **login** to a GameAnalytics account directly in the editor.

Using the login you can easily select from all your registered games and have the keys configured automatically. If you do not have an account you can sign up, and even create a new studio and game through the editor.

> :information_source:
> Read more [here](Sign up and login) about Sign up and login.

<br>
##Setup
In the Setup tab you specify the game keys and the build version. Additionally you can setup Custom Dimensions and Resource Types.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/setup.png)

######Game Key + Secret Key
The key pair identify your game and is used in all communication with GameAnalytics servers.  
######Build
Specifying a build version will (for example) allow you to filter by build in the GameAnalytics dashboards.

> :information_source:  
> The build version should be used for changing **production** builds of the game.  
> We recommend creating a separate game when **implementing** or **testing** the SDK.

######Custom Dimensions
Any Custom Dimensions that you use when you send events to GameAnalytics must first be white listed here. If you attempt to use a Custom Dimension which is not specified here that action will be ignored.

Custom Dimensions can be added and/removed from each of the three Custom Dimension lists.

> :information_source:  
> For more information about Custom Dimensions go here link.

######Resource Types
Any Resource Currencies and Resource Item Types that you use when you send Resource events to GameAnalytics must first be white listed here. If you attempt to use a value which is not specified here that action will be ignored.

Resource Currencies and Resource Item Types can be added and/removed here.

> :information_source:  
> For more information about Resource Types go here link.

<br>
##Advanced
The Advanced tab contains optional settings related to automatically submitting events to GameAnalytics. Additionally the Advanced tab allows you to specify debug settings.


![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/advanced.png)  

####Advanced Settings

######Submit Errors
Enable this to catch error and exception messages within Unity when the game is running and submit them to GameAnalytics. This is useful for discovering unforeseen issues after the game has been launched. It will submit an `error` event using the type **error**, **warning** or **critical**.  

> :information_source:  
> After a game has been launched it will only send a maximum of **10** error events automatically. Some games can generate a lot of exceptions and this cap will prevent degraded performance and unintended bandwidth usage.  

######Submit Average FPS
Enable this to calculate and submit average FPS automatically.  
The frame rendering will be monitored during an interval of **20** seconds. Then a `design` event called **GA:AverageFPS** is submitted with the average FPS as a value, and the name of the scene, as the area.

> :information_source: &nbsp;**FPS**  
> The SDK can monitor your frames-per-second (FPS) and automatically send events. The **average** FPS is useful for general performance overview, but it will not detect critical FPS **drops**. These drops are often considered more annoying than a low (but steady) average FPS.  

######Submit Critical FPS
Enable this to automatically submit an event when sudden drops in FPS are detected.  
The critical FPS is monitored by calculating average FPS over the last second. If this should drop below **10** it will register this occurrence. After **20** seconds it will select the lowest critical FPS registered (if any) and submit a `design` event called **GA:CriticalFPS** with the critical average FPS as a value and the name of the scene as the area.


####Debug Settings
The SDK is designed to be as silent as possible and use few resources. You will therefore not get much information by default if errors occur.  

You can enable debug output for the **Unity editor** and/or **build**, in addition to extra verbose logging.

The SDK consist of Unity code (C# wrapper) that call code inside a native library (e.g. iOS objective-C). When playing in the editor the native code is not compiled/used. Detailed debug information is **generated from native code**. It is therefore needed to create a Unity build and compile/launch the game in native to get access to detailed debug information.

![](http://public.gameanalytics.com/resources/images/sdk_doc/unity_mobile_sdk/unity_mobile_sdk_debug_flow_500.png)

######Info Log Editor
When playing in the editor you will get output whenever an analytics event is **added from Unity code**. It will **not** submit (from native code) as this part of the SDK is not compiled when playing in the editor. The events are not validated yet and you will therefore not get any errors related to validation or authentication.  
> :information_source:
> Use editor debugging to verify events are called at the correct time and with the intended data

######Info Log Build
When your game is built for native mobile code (e.g. Xcode) basic debug information will be output from native code.

######Verbose Log Build
Enable this option to show full verbose log information in native builds. Note that the JSON data sent to the servers will be displayed, which is a lot of information, and may clutter your log.


<br><br>
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/ga_logo_github_medium.png) **GameAnalytics object**](GameAnalytics object)