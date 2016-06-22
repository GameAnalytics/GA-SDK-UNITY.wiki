##Unity 5
Unity 5 can build the SDK for the Android platform without any modification.
<br>

##Unity 4.6.x
To build for Android using Unity 4.6.x it is needed to **unzip** the file located in **Plugins/Android /unity-4.6-support.zip**. The contents should be placed **directly** in the **Plugins/Android folder**.  

This will resolve any error related to **google_play_services_version**.

#####Zip file contents
- google-play-services_lib (folder with files)  
- android-support-v4.jar

##Merging AndroidManifest
If you are using other plugins which have their own AndroidManifest.xml file then you may get build errors. You can delete the AndroidManifest that comes with the GameAnalytics SDK, as long as you include the following in the AndroidManifest you are using:

``` xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE"/>
```

and:

``` xml
<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" /> 
```

###Storage permissions
**READ_EXTERNAL_STORAGE** and **WRITE_EXTERNAL_STORAGE** permissions are optional. If the user's device has Android API level 19 (Kitkat) or above, the SDK will try use **context.getExternalCacheDir()** (if it exists) to store its internal database, as the database can reach up to 10MB if the user keeps being offline for longer periods of time while playing to still be able to send the events when the user is back online. If the device is less than Android API level 19 (Kitkat) but if **READ_EXTERNAL_STORAGE** and **WRITE_EXTERNAL_STORAGE** permissions have been added the SDK will also try to use **context.getExternalCacheDir()**. If the none of the previous mentioned conditions have been met, then **context.getCacheDir()** will be used for storage of the internal database.

##Conflicting Google Play Services library
If you are using other plugins which include their own Google Play Services library then you may get build errors.

A popular example of this is if you're including the **Chartboost** SDK. In this case it should work to delete the "google-play-services_lib" folder which was added when importing the Charboost SDK package.

Another option is to delete the following two files that comes with the GameAnalytics SDK:
- play-services-ads-8.4.0.arr
- play-services-basement-8.4.0.arr

This approach should work with any plugin that includes the Google Play Services library.


<br><br>
[**NEXT &nbsp;→**](About Events)