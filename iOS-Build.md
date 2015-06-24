# Build script - Unity 5
A Unity build-script (GameAnalytics → Editor → GA_PostprocessBuild.cs) will configure the generated Xcode project automatically during the build phase.  
This is only supported in Unity 5.

# Manual configuration
If you are not using Unity 5 then you need to configure build settings manually. In Xcode go to the configuration section called **Build Phases** and locate the **Link Binary With Libraries**. Add the following.

- AdSupport.framework
- SystemConfiguration.framework (included by Unity by default)
- libsqlite3.dylib
- libz.dylib
- libGameAnalytics.a

![](http://public.gameanalytics.com/resources/images/sdk_doc/native_ios/xcode_libs.png?nocache=1)

> :information_source:  
> A Unity game will automatically include additional libraries that are not listed above.

<br>
> :warning: <br>
> Are you deploying **testflight** builds?  
> Please note that every launch of a testflight game will **generate a new user**. This is due to how testflight is simulating certain device identifiers. A **testflight** game will register the same user as a "New User" each time the game is launched.<br>
> Once it is deployed to the app store (or run locally on an actual device) it will track users metrics correctly.

<br><br>
[**NEXT &nbsp;→**](Android Build)