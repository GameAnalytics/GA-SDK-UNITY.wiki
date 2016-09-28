##Settings  
To access settings you need to locate and select the **Settings** GameObject. Settings can be found under Resources/GameAnalytics or by going to the menu **Window → GameAnalytics → Select Settings**.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/select_settings.png)

###Settings for Unity 4.6.x when targeting mobile platforms
You need to tell the GameAnalytics SDK that you are targeting mobile platforms when using the package for Unity 4.6.x. Go to **Window → GameAnalytics → Exclude GA Mono DLLs**. When switching to targeting other platform than mobile simply select the **Include GA Mono DLLs option**.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/Exclude+Mono+DLLs.png)

<br>
##Account
On the account tab you can **sign up** or **login** to a GameAnalytics account directly in the editor.

> :information_source: <br>
> Read [here](Sign up and login) about signup and login through the editor.

<br>
##Setup
In the Setup tab you specify the **game keys** and the **build** version.  
Additionally you can configure available **custom dimensions** and **resource types**.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/setup.png?1=1)

<br>
######Game Key + Secret Key
For each platform you need to configure a set of game keys.
> :information_source:  
> **game key** is a unique identifier for your game.  
> **secret key** is used to protect event data from being tampered with as it travels to the GameAnalytics servers. 

<br>
######Build
Build is used to specify the current version of your game. Specify it using a string.  
Recommended to use a 3 digit version like [major].[minor].[patch] 

> :information_source:  
> The build version should be used for changing **production** builds of the game.  
> We recommend creating a separate game when **implementing** or **testing** the SDK.

<br>
######Custom Dimensions
During gameplay it is possible to set values for 3 different custom dimensions. For each **custom dimension** it is needed specify a whitelist. You cannot set a **custom dimension** value unless it is specified here first.

> :information_source:  
> For more information about **custom dimensions** go [here](http://www.gameanalytics.com/docs/custom-dimensions).

<br>
######Resource Currency and Item Types
When submitting resource events you specify a **resource currency** and **resource item type**. It is needed to specify a whitelist for each of these. You cannot submit a resource event using other values than specified here.

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/custom_dimensions_and_resources.png)

<br>
>:information_source:  
> Each **resource currency** string should only contain [A-Za-z] characters.  

<br>
##Advanced

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/advanced.png?b=4&b=f)

####Advanced Settings

######Use custom id
The SDK will automatically generate a user id and this is perfectly fine for almost all cases. Sometimes it is useful to supply this user_id manually - for example if you download raw data for processing and need to match your internal user id (could be a database index on your user table) to the data collected through GameAnalytics. 

Note that if you introduce this into a game that is already deployed (using the automatic id) it will start counting existing users as **new users** and your metrics will be affected. Use this from the start of the app lifetime.

Use the following piece of code to set the custom user id:
``` c-sharp
 GameAnalytics.SetCustomId("user1234567879");
```

> :information_source:  
> When using custom id you need to remember GameAnalytics will first be fully initialized when you have set the custom id. No events can be sent before GameAnalytics is fully initialized. 

######Use manual session handling
If enabled manual session handling will be enabled automatically just before initialization. To manual enable or disable session handling later on call this:
``` c-sharp
 GameAnalytics.SetEnabledManualSessionHandling(true);
```

<br>
Read more about sessions [here](Session Handling) including **manual session handling**.

<br>
######Submit Errors
Enable this to catch error and exception messages within Unity when the game is running and submit them to GameAnalytics. This is useful for discovering unforeseen issues after the game has been launched. It will submit an `error` event using the type **error**, **warning** or **critical**.  

> :information_source:  
> After a game has been launched it will only send a maximum of **10** error events automatically. Some games can generate a lot of exceptions and this cap will prevent degraded performance and unintended bandwidth usage.  

<br>
######Submit Average FPS
Enable this to calculate and submit average FPS automatically.
The frame rendering will be monitored during an interval of **20** seconds. Then a **design** event called **GA:AverageFPS** is submitted with the average FPS as a value.

<br>
######Submit Critical FPS
The **average** FPS is useful for general performance overview, but it will not detect critical FPS **drops**. These drops are often more noticeable by players versus a low (but steady) average FPS.  

Enable the **critical fps** detection to submit an event when sudden drops in FPS are detected. This is done by calculating average FPS over the last second. If this should drop below **10** it will register this occurrence internally. After **20** seconds it will select the lowest critical FPS registered (if any) and submit a **design** event called **GA:CriticalFPS** with the critical average FPS.

<br>
####Debug Settings
The SDK is designed to be as silent as possible and use few resources. You will therefore not get much information by default when actions or errors occur.  

The SDK consist of Unity code (C# wrapper) that call code inside some native libraries (iOS / Android). When playing in the editor the native code is **not** compiled/used. To get the detailed console output  **generated from native code** it is needed to compile/launch the game in native.

<br>
######Info Log Editor
When playing in the editor you will get output whenever an event is **added from Unity code**. It will **not** submit (from native code) as this part of the SDK is not compiled when playing in the editor. The events are not validated yet and you will therefore not get any errors related to validation or authentication.  
> :information_source:  
> Use editor debugging when implementing events into your game to verify events are called at the correct place/time and with the intended data.

<br>
######Info Log Build
The **info log** will output basic information about what is happening when your game is built for native.

<br>
######Verbose Log Build
The **verbose log** will output the event JSON data that is being sent to the GameAnalytics servers when your game is built for native.


<br><br>
[**NEXT &nbsp;→**](GameAnalytics object)