## What is the GameAnalytics object?
The GameAnalytics object is a Unity gameobject that should be placed inside your initial scene. It is `required` and used to handle **initialization** when the game is launched.


> :information_source:
> Read more [here](Settings) about all the settings available for the SDK.

 
## Create a GameAnalytics gameobject

Open the **intial scene** the game will load. Then select:  
**Window** > **GameAnalytics** > **Create GameAnalytics object**  

A GameAnalytics object will be placed in the scene you are currently on (remember to save the scene to keep the changes).

> :warning:  
> Make sure only one GameAnalytics object exists in your entire game.  
> It will not be destroyed upon scene changes.  

 
## When to log events?

Unity provide the GameObject methods called [awake and start](https://unity3d.com/learn/tutorials/modules/beginner/scripting/awake-and-start).  
First all GameObjects get the **awake** call. When every awake is done then all GameObjects get the **start** call.  
 
<u>The execution order for each is not fixed</u>.  
 
The GameAnalytics settings GameObject is initializing in the **awake** method, but other GameObjects could have had their awake call happen before this.  

Therefore when submitting events from GameObjects in Unity it is recommended to do this after (or inside) the **start** method. This will ensure everything is ready.

If an event is submitted before initialize then the log will output something like this.
```shell
Warning/GameAnalytics: Could not add design event: Datastore not initialized
``` 
 
 
> :information_source:  
> No events are actually being generated in the Editor. You need to build and run the game for the platform of your interest.
> Read more about Unity execution order [here](http://docs.unity3d.com/Manual/ExecutionOrder.html). 


  
[**NEXT &nbsp;→**](iOS-Build)