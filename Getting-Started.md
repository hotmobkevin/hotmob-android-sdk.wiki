# Getting Started
This document describes the detailed process of integrating the Hotmob SDK with your mobile application. If you have any questions, don't hesitate to email us at sdk.support@hot-mob.com

Here are the basic integration steps:  
1. Download the Hotmob SDK  
2. Add the SDK into your project.  
3. Create and enable banner and/or popup ads.  

# Download the Hotmob iOS SDK
The current version of the SDK is v4.0.0(beta).
Download the latest SDK [here](https://github.com/hotmobmobile/hotmob-android-sdk/archive/master.zip).

# Integrate the Hotmob Android SDK

1.) Import the SDK into porject
### Android Studio 
### Eclipse
2.) Modify Manifest XML
Open AndroidManifest.xml from your project. Add the following lines inside the <manifest> tag of the manifest:
```xml
<uses-permission android:name="android.permission.BLUETOOTH" />
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.RECEIVE_BOOT_COMPLETED" />
<uses-permission android:name="android.permission.GET_TASKS" />
<uses-permission android:name="android.permission.READ_PHONE_STATE" />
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
3.) Extents the BaseActivity on All Activity in the Project.

```java
public class MainActivity extends BaseActivity{

}
```
When affiliate using third-party library as BaseActivity please following the guideline to modify the Library.

Add static varable
```java
public static boolean isAppWentToBg = false;
public static boolean isWindowFocused = false;
public static boolean isBackPressed = false;
static PowerManager powerManager;
public boolean isCreatedBanner = false;
Handler handler;
```
Add Private function
```java
private void applicationWillEnterForeground() {
    if (isAppWentToBg) {
        isAppWentToBg = false;
        Intent intent = new Intent("kHotmobResumeAppNotification");
        LocalBroadcastManager.getInstance(this).sendBroadcast(intent);
    }
}

private void applicationDidEnterBackground() {
    if (!isWindowFocused) {
        isAppWentToBg = true;
        Intent intent = new Intent("kHotmobResignActiveNotification");
        LocalBroadcastManager.getInstance(this).sendBroadcast(intent);
    }
}

private void activityDidChange(){
    Intent intent = new Intent("kHotmobActivityFocusDidChange");
    LocalBroadcastManager.getInstance(this).sendBroadcast(intent);
}

private void reloadBanner(){
    Intent intent = new Intent("kHotmobReloadBanner");
    LocalBroadcastManager.getInstance(this).sendBroadcast(intent);
}
```

xxx
```java
@Override
protected void onStart() {
    super.onStart();
    powerManager = (PowerManager) getSystemService(POWER_SERVICE);
    applicationWillEnterForeground();
}

@Override
protected void onStop() {
    super.onStop();
    applicationDidEnterBackground();
}

@Override
public void onBackPressed() {
    super.onBackPressed();
    if (this instanceof HotmobDemoMainActivity) {
        return;
    } else {
        isBackPressed = true;
    }
}

@Override
protected void onResume() {
    super.onResume();
    handler = new Handler();
    handler.postDelayed(new Runnable() {
        @Override
        public void run() {
            activityDidChange();
        }
    }, 400);
    if (this.isCreatedBanner){
        handler.postDelayed(new Runnable() {
            @Override
            public void run() {
                reloadBanner();
            }
        }, 400);
    }
}

@Override
protected void onPause() {
    super.onPause();
    if (!this.isCreatedBanner){
        this.isCreatedBanner = true;
    }
}
```