##Business Events

Business events are used to track real money transactions in-game. Additionally fetch and attach the in-app purchase receipt for purchase validation.

Jailbroken devices can pollute this metric and we therefore provide **receipt validation**. Submit the receipt with the event and the GA servers will then validate the transaction. 

<!--
>:information_source: <br>
> For more information on purchase validation read [here](www.gameanalytics.com) TODO. 
-->
<br>
To add a business event call the following function:
``` C#
GameAnalytics.NewBusinessEvent (string currency, int amount, string itemType, string itemId, string cartType, string receipt, bool autoFetchReceipt)
```
<br>

Field            | Type    | Required  | Description
---------------- | ------- | --------- | -------------
currency         | string  | yes       | Currency code in ISO 4217 format. (e.g. USD).
amount           | int     | yes       | Amount in cents (int). (e.g. 99).
itemType         | string  | yes       | Item Type bought. (e.g. Gold Pack).
itemId           | string  | yes       | Item bought. (e.g. 1000 gold).
cartType         | string  | yes       | Cart type.
receipt          | string  | yes       | Transaction receipt string. (can be null).
autoFetchReceipt | bool    | yes       | If true the SDK will ignore the receipt parameter and attempt to automatically get the receipt.

<br>
If the receipt is **null** (or is an invalid receipt) and autoFetchReceipt=false then the GA servers will register that amount as **not validated**. 

Business event with auto fetch receipt (iOS7+)
-------------------------
Using an alternative method it is possible to let the SDK **retrieve the receipt automatically** when called directly after a successful in-app purchase. The code performed by the SDK is identical (almost) to the objective-c example above for iOS7+.

> :warning:  
> Using this method on **iOS6.x** devices will cause the business event to be ignored.

``` C#
 GameAnalytics.NewBusinessEvent("USD", 999, "Weapon", "SwordOfFire", "Menu", null, true);
```

<br>
> :information_source:  
> For more information regarding the business events go [here](http://www.gameanalytics.com/docs/ga-data/).

<br><br>
[**NEXT &nbsp;→**](Resource Event)