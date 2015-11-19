# Build script - Unity 5 / Xcode7
A Unity build-script (GameAnalytics → Editor → GA_PostprocessBuild.cs) will configure the generated Xcode project automatically during the build phase.  
This is only supported in Unity 5 (supporting the post-build) and Xcode7+ (using the .tbd libraries).


# Build script - Unity 4.6
The XCode API is only directly included in Unity 5 but the XCode API is actually packaged with Unity 4.6 you just need to copy **UnityEditor.iOS.Extensions.Xcode.dll** into the plugins folder. Under Mac OS X it found at _/Applications/Unity/Unity.app/Contents/PlaybackEngines/iossupport_ and under Windows it is found at _C:\Program Files\Unity\Editor\Data\PlaybackEngines\iossupport_ (both assuming you installed Unity at the default location). The last thing you need to do is open the GA_PostprocessBuild.cs file (located under GameAnalytics/Editor) and comment out the first line with&hellip;

``` C#
#if !UNITY_4_6
```

and the last line with 

``` C#
#endif
```

# Manual configuration
If you are not using Unity 5 (or the process above) then you need to configure build settings manually. In Xcode go to the configuration section called **Build Phases** and locate the **Link Binary With Libraries**. Add the following for **Xcode7** (using .tbd libraries).

- AdSupport.framework
- SystemConfiguration.framework (included by Unity by default)
- libsqlite3.tbd
- libz.tbd
- libGameAnalytics.a

![](http://public.gameanalytics.com/resources/images/sdk_doc/native_ios/xcode_libs.png?nocache=7)

> :information_source:  
> A Unity game will automatically include additional libraries that are not listed above.

<br>
> :warning: <br>
> Are you deploying **testflight** builds?  
> Please note that every launch of a testflight game will **generate a new user**. This is due to how testflight is simulating certain device identifiers. A **testflight** game will register the same user as a "New User" each time the game is launched.<br>
> Once it is deployed to the app store (or run locally on an actual device) it will track user metrics correctly.

<br><br>
[**NEXT &nbsp;→**](Android Build)