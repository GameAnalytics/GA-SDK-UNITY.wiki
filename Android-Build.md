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
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
```

and:

``` xml
<meta-data android:name="com.google.android.gms.version" android:value="@integer/google_play_services_version" /> 
```

<br>
```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
```

>:bulb:
> WRITE_EXTERNAL_STORAGE is not needed anymore when using v2.3.1 and above. On API Level 19 and above context.getExternalCacheDir() is used (or else context.getCacheDir() if no external storage is available). If you want to use context.getExternalCacheDir() for API Level 18 and below you have to add the write permission or else it will just use context.getCacheDir().

##Conflicting Google Play Services library
If you are using other plugins which include their own Google Play Services library then you may get build errors.

A popular example of this is if you're including the **Chartboost** SDK. In this case it should work to delete the "google-play-services_lib" folder which was added when importing the Charboost SDK package.

Another option is to delete the following two files that comes with the GameAnalytics SDK:
- play-services-analytics-7.5.0.arr
- play-services-base-7.5.0.arr

This approach should work with any plugin that includes the Google Play Services library.


<br><br>
[**NEXT &nbsp;→**](About Events)