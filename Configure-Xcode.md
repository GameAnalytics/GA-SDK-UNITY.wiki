When building your project for Xcode you need to configure some build settings. In Xcode's "Build Phases" section add the following to "Link Binary With Libraries":
- AdSupport.framework
- SystemConfiguration.framework (included by Unity by default)
- libsqlite3.dylib
- libz.dylib
- libGameAnalytics.a

![](http://public.gameanalytics.com/resources/images/sdk_doc/native_ios/xcode_libs.png?nocache=1)

Note that a Unity game automatically includes other libraries than those listed above.

<br>
> :warning: <br>
> If you are deploying **testflight** builds then please note that every launch of the game will **generate a new user**. This is due to how testflight is simulating certain device identifiers. A **testflight** game will register the same user as a "New User" each time the game is launched.<br>
> Once it is deployed to the app store (or run locally on an actual device) it will track users (returning etc.) correctly.

<br><br>
[**NEXT &nbsp;→**](About Events)