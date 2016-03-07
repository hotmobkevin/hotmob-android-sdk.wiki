# Getting Started
This document describes the detailed process of integrating the Hotmob SDK with your mobile application. If you have any questions, don't hesitate to email us at sdk.support@hot-mob.com

Here are the basic integration steps:  
1. Download the Hotmob SDK  
2. Add the SDK into your project.  
3. Create and enable banner and/or popup ads.  

# Download the Hotmob iOS SDK
The current version of the SDK is v4.1.0(beta).
Download the latest SDK [here](https://github.com/hotmobmobile/hotmob-android-sdk/archive/master.zip).

# Integrate the Hotmob Android SDK

1.) Import the SDK into porject

2.) Modify Manifest XML
Open AndroidManifest.xml from your project. Add the following lines inside the <manifest> tag of the manifest:
```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.GET_TASKS" />
```
And add the following lines inside the <application> tag of the manifest:
```xml

<meta-data
    android:name="com.google.android.gms.version"
    android:value="@integer/google_play_services_version" />

<activity
    android:name="com.hotmob.android.activity.HotmobPopupActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:theme="@android:style/Theme.Translucent.NoTitleBar" >
</activity>
<activity
    android:name="com.hotmob.android.activity.HotmobBrowserActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:theme="@android:style/Theme.Translucent.NoTitleBar" >
</activity>
<activity
    android:name="com.hotmob.android.activity.HotmobSurveyActivity"
    android:configChanges="orientation|keyboardHidden"
    android:theme="@android:style/Theme.Translucent.NoTitleBar" >
</activity>
<activity
    android:name="com.hotmob.android.activity.HotmobVideoActivity"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:screenOrientation="sensor"
    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" >
</activity>
<activity 
    android:name="com.hotmob.android.video.HotmobVideoPlayer"
    android:configChanges="keyboardHidden|orientation|screenSize"
    android:screenOrientation="sensor"
    android:theme="@android:style/Theme.Translucent.NoTitleBar.Fullscreen" >
</activity>
```
3.) Override the BaseActivity and extent the BaseActivity on All Activity in the Project.

```java
public class BaseActivity extends Activity{
    @Override
    protected void onStart() {
        super.onStart();

        HotmobHandler.getInstance(this).onStart();
    }
    @Override
    protected void onStop() {
        super.onStop();

        HotmobHandler.getInstance(this).onStop();
    }

    @Override
    public void onBackPressed() {
        if (!HotmobHandler.getInstance(this).hotmobBackButtonPressed()){
            super.onBackPressed();
        }else {
            HotmobHandler.getInstance(this).onBackPressed();
        }
    }

    @Override
    protected void onResume() {
        super.onResume();

        HotmobHandler.getInstance(this).onResume();
    }

    @Override
    protected void onPause() {
        super.onPause();

        HotmobHandler.getInstance(this).onPause();
    }
}
```


When affiliate using third-party library as BaseActivity please following the guideline to modify the Library.
