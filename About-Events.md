## About Events

An event should be added when **an important action** is happening in your game.
Some very frequent events should be aggregated locally (sum) during a level and then submitted in one event (like coin pickups). 
    
GameAnalytics cover general areas.
 - **monetization** (business)
 - **virtual economy** (resource)
 - **progression**  
  
But also provide more flexibility in the **design** event specifying custom event id's.

Games are different! Therefore the events that make sense to track will be different.  

<br>
> :warning:  
> Event id's are strings separated by colons defining an event hierarchy - like `"kill:robot:large"`.  
> It is important to not generate an excessive amount of unique nodes possible in the event hierarchy tree.  
>
> A bad implementation example.  
> [level_name]:[weapon_used]:[damage_done]  
>  
> level_name could be 100 values, weapon_used could be 300 values and damage_done could be 1-5000 perhaps.
> This will generate an event hierarchy with:  
>  
> 100 * 300 * 5000 = 150M possible nodes.  
>
> This is far too many. Also the damage should be put as a value and not in the event string. The processing will perhaps be blocked for a game doing this and cause other problems when browsing our tool.  
>  
> The maximum amount of unique nodes generated should be around 10k.  

<br>
> :information_source:  
> Please read our event guide [here](http://www.gameanalytics.com/docs/ga-data/).<br>
> You will get the most benefit of GameAnalytics when understanding **what** and **how** to track.

<br><br>
[**NEXT &nbsp;→**](Business Event)