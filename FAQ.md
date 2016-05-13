Handling of NoClassDefFound exception after integrating Hotmob Android SDK v4.1.2 into Eclipse project
===
If NoClassDefFound exception found after integrating Hotmob Android SDK v4.1.2 into Eclipse project, please make the following changes:

1.) Open AndroidManifest.xml of Hotmob_Android_SDK_4 project.  
2.) In the XML, change the package from “com.hotmob.android.sdk” to “com.hotmob.sdk” 

i.e. From:
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.hotmob.android.sdk"
    android:versionCode="1"
    android:versionName="1.0" >
```
To:
```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.hotmob.sdk"
    android:versionCode="1"
    android:versionName="1.0" >
```
3.) Build and run the application again.
