GameAnalytics Unity SDK is available either as a **Unity package** or directly from the Github repository.

> :warning:
>   
> The Unity package importer can only add/update files and deprecated files might remain. If you experience any issues then perform a **clean** import. 
> Do this by deleting the old version of the package files from your project before importing.

> ℹ️ 
>
> At this stage you should make sure the Unity environment has been already configured with the modules for the platforms you are targeting. If you are targeting iOS, this is a good time to go to **Build Settings** > **iOS** and make sure the iOS module is loaded and you can create iOS builds. 

## Unity package download
Download the latest package for Unity 5 directly from our servers.  
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](http://download.gameanalytics.com/unity/GA_SDK_UNITY.unitypackage) 

Download the latest package for Unity 4.6.x directly from our servers.  
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/btn_download.png)](http://download.gameanalytics.com/unity/GA_SDK_UNITY_4.unitypackage) 

In the Unity editor go to  **Assets** > **Import Package** > **Custom Package**.  
Browse to the package location on your hard disk.  
Leave all the files checked and click “Import”.  

![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/import.png)  

## Repository download
You can also download all the files directly from the repository. Use the "Download ZIP" button.

Unzip the GameAnalytics files and copy them all into the "Assets" folder in your Unity project.

## Verify installation
Look in the **Window** menu in the Editor and there will be a **GameAnalytics** entry.  
![](http://public.gameanalytics.com/resources/images/sdk_doc/wrapper_unity/select_settings.png)  
Unity might need a few seconds to process the new files before the menu show up.
  
[**NEXT &nbsp;→**](iOS-and-tvOS-fix)