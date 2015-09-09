##Unity 5
Unity 5 can build the SDK for the Android platform without any modification. Make sure your Android keys are setup correctly under the [Settings](Settings#setup) Setup tab.  
<br>

##Unity 4.6.x
To build for Android using Unity 4.6.x it is needed to **unzip** the file located in **Plugins/Android /unity-4.6-support.zip**. The contents should be placed **directly** in the **Plugins/Android folder**.  

This will resolve any error related to **google_play_services_version**.

#####Zip file contents
- google-play-services_lib (folder with files)  
- android-support-v4.jar

<br>
> :information_source:  
> For Android a special **Business Event** is used. It will validate in-app purchases from the Google Play Store. To learn more about Business Events go [here](Business Event).

<br><br>
[**NEXT &nbsp;→**](About Events)