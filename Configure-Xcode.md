When building your project for Xcode you need to configure some build settings. In Xcode's "Build Phases" section add the following to "Link Binary With Libraries":
- AdSupport.framework
- SystemConfiguration.framework (included by Unity by default)
- libsqlite3.dylib
- libz.dylib
- libGameAnalytics.a

![](http://public.gameanalytics.com/resources/images/sdk_doc/native_ios/xcode_libs.png)

Note that a Unity game automatically includes other libraries than those listed above.

<br><br>
[**NEXT &nbsp;→**](About Events)