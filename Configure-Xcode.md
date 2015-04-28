When building your project for Xcode you need to configure some build settings. In Xcode's "Build Phases" section add the following to "Link Binary With Libraries":
- AdSupport.framework
- SystemConfiguration.framework
- libsqlite3.dylib
- libz.dylib
- libGameAnalytics.a

(TODO insert image showing this)

<br><br>
[![](http://public.gameanalytics.com/resources/images/sdk_doc/general/ga_logo_github_medium.png) **About Events**](About Events)