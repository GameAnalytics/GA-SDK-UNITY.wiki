The Unity SDK support both **iOS** and **tvOS**.  

However Unity (at the moment) **does not** set the correct platform when including the tvOS files. This can result in the following error when building for both iOS and tvOS.

``` terminal
duplicate symbol _OBJC_CLASS_$_GameAnalytics in: 
/XCode/Libraries/Plugins/iOS/libGameAnalytics.a(GameAnalytics.o) 
/XCode/Libraries/Plugins/tvOS/libGameAnalyticsTVOS.a(GameAnalytics.o)
```

This is easily fixed however.  

In your project file hierarchy navigate to **/Plugins/tvOS/** and select each file. In the inspector window view the list of the platforms that this file will be included in. Select only **tvOS** for these files.  

[![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/iostvosfix.png)](http://download.gameanalytics.com/unity/GA_SDK_UNITY.unitypackage) 

<br><br>
[**NEXT &nbsp;→**](Sign up and login)