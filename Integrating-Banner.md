# Banner Integration for Android
This document describes the detail process of integrating the Hotmob banner into your mobile application.

# Prerequisites
* Integrated Hotmob Android SDK into your application project.
* Please contact Hotmob to obtain corresponding Ad Code for your integration.

# Sample Code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-android-sdk/archive/master.zip).


# Basic Integration

1.) Create the HotmobManagerListener for the callback method.
```java
HotmobManagerListener listener = new HotmobManagerListener() {
     @Override
     public void didLoadBanner(View bannerView) {
         mBannerLayout.addView(bannerView);
     }
};
```

2.) Request the HotmobBanner 

```java
View bottomBannerView = HotmobManager.getBanner(getActivity(), listener, HotmobManager.getScreenWidth(getActivity()), identifier, adCode);
```
You can set any String value into identifier.
For adCode, please contact Hotmob to obtain suitable ad code.

3.) Callback method didLoadBanner: will execute when the HotmobBanner ready. Add the banner into the current view as a subview.
```java
@Override
public void didLoadBanner(View bannerView) {
     mBannerLayout.addView(bannerView);
}
```

4.) `openNoAdCallback:` - This function will be called when there is no banner ad returns.
```java
@Override
public void openNoAdCallback(View bannerView) {
     // Add your implementation here.
}
```