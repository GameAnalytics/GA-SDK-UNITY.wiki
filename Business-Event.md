## Business Events (with validation)

Business events are used to track in-app purchases with real money.

> :information_source:  
> Mobile games can be hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.

>:warning: <br>
> Some configuration is needed before receipt validation will be active.  
> Read information about validation and requirements for different platforms [here](http://www.gameanalytics.com/docs/purchase-validation). 

Receipt validation in Unity is supported for the following stores.
 - **App Store** (iOS)
 - **Google Play Store** (Android)

<br>
Add a business event with validation. Examples for iOS / Android.
``` C#
// Android - Google Play
GameAnalytics.NewBusinessEventGooglePlay (string currency, int amount, string itemType, string itemId, string cartType, string receipt, string signature)

// iOS - with receipt
GameAnalytics.NewBusinessEventIOS (string currency, int amount, string itemType, string itemId, string cartType, string receipt)

// iOS - with autoFetchReceipt
GameAnalytics.NewBusinessEventIOSAutoFetchReceipt (string currency, int amount, string itemType, string itemId, string cartType)
```
<br>

Field            | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
currency         | string  | Currency code in ISO 4217 format. | USD
amount           | integer | Amount in **cents**. | 99 is 0.99$
itemType         | string  | The type / category of the item. | GoldPacks
itemId           | string  | Specific item bought. | 1000GoldPack
cartType         | string  | The game location of the purchase.<br>Max 10 unique values. | EndOfLevel

<br>

iOS Fields          | Type    | Description | Example
:--------------- | :------ | :------------- | :----------
receipt          | base64 string  | The App Store receipt. Null allowed.<br>Read about App Store receipt [here](https://developer.apple.com/library/ios/releasenotes/General/ValidateAppStoreReceipt/Chapters/ValidateRemotely.html). | null

<br>
  
Android - Google Play Fields          | Type    | Description
:--------------- | :------ | :------------- 
receipt          | string  | INAPP_PURCHASE_DATA.<br>Null allowed.<br>Read about Android receipt [here](https://developer.android.com/google/play/billing/billing_reference.html#getBuyIntent).
signature          | base64 string  | INAPP_DATA_SIGNATURE.<br>Null allowed.<br>Read about Android signature [here](https://developer.android.com/google/play/billing/billing_reference.html#getBuyIntent).

###Android receipt contents

```
{
    "orderId": "<order_id>",
    "packageName": "<package_name>",
    "productId": "<product_id>",
    "purchaseTime": 1484080095335,
    "purchaseState": 0,
    "purchaseToken": "<purchase_token>"
}
```

<br>
> :warning: 
> The receipt assigned to the Android business event method should not be base64 encoded. The GameAnalytics Android library will encode the receipt for you.

<br>
### iOS with AutoFetchReceipt
The method **NewBusinessEventIOSAutoFetchReceipt** will attempt to locate the latest receipt in iOS native code and submit the event if found. **iOS7+** only.

> :warning:  
> The method **NewBusinessEventIOSAutoFetchReceipt** will ignore business events on devices below **iOS7**. Specify the receipt manually to support older iOS versions.

<br>
> :information_source:  
> Read more information about the business event [here](http://www.gameanalytics.com/docs/ga-data/).

<br>
###How to get receipts when using Unity IAP service

The ```IStoreController``` object that you used to initialise the Unity IAP service contains all the products available for purchase declared by you as well as the receipts.

The receipts can be accessed as following:

```
	private IStoreController controller;
	private IExtensionProvider extensions;
..
// how to access the receipt of a product
		foreach (var product in controller.products.all) {
			string receipt = product.receipt;
		}
```

On *iOS* you need to send the entire payload while for *Android* we should receive only the contents of the json field inside the payload. Information about these can be found in the Unity documentation about the [receipts](https://docs.unity3d.com/Manual/UnityIAPPurchaseReceipts.html).

> :warning: We do not support purchase validation for any of the other platforms listed by Unity (Mac App store or Windows store).

<br><br>
[**NEXT &nbsp;→**](Resource Event)