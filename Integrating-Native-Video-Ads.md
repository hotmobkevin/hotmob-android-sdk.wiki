# Native Video Ads Integration for Android
This document describes the detail process of integrating the Hotmob Banner and Popup Ad with Native Video Ads into your mobile application.

# Prerequisites
* Integrated Hotmob Android SDK into your application project.
* Please contact Hotmob to obtain corresponding Ad Code for your integration.

# Sample code
You can get the sample code from [here](https://github.com/hotmobmobile/hotmob-android-sdk/archive/master.zip).

# Basic Integration
For Banner integration, please refer to "[Integrating Banner](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Integrating-Banner)".

# Handling Native Video Ads auto-pause while scroll-off screen
If want to have the auto play or pause function when scroll-on or scroll-off screen can reference the following coding.

If the superview of the banner can use OnScrollListener, the banner need to have the auto play or pause function.
```java
listView.setOnScrollListener(new AbsListView.OnScrollListener() {
    @Override
    public void onScrollStateChanged(AbsListView view, int scrollState) {

    }

    @Override
    public void onScroll(AbsListView view, int firstVisibleItem, int visibleItemCount, int totalItemCount) {
        updateBannerPosition();
    }
});
```

Also create a new method to notify HotmobManager for updating banner position:
```java
    private void updateBannerPosition(){
        HotmobManager.updateBannerPosition(this.getActivity());
    }
```

# Avoid audio source overlapping
Hotmob Native Video Ads can play the Video Ads with sound playing. When there is other audio source playing sound, the sounds from Native Video Ads and the audio source will be overlapped.

When Native Video Ads need to play sound or stop play sound the following callback will fired. Affiliate should pause audio streaming in your application.

```java
@Override
public void didVideoPlayerMuteStatusChanged(HotmobController controller, boolean isMute){
    // Add your implementation here.
}
```

If that have any question on this part. Please contact us.