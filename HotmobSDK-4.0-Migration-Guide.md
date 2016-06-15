HotmobSDK 4.0 is the latest major release of HotmobSDK. As a major release, following [Semantic Versioning](http://semver.org/) conventions, HotmobSDK 4.0 introduces several API changes with its new architecture, which introduce a new concept 'Manager' and some new advertisement format.

This guide is provided in order to ease the transition of existing application using HotmobSDK 3.x to the latest APIs, as well as explain the design and structure of new and changed functionality. 

What News
---

#### HotmobManager

One of the most significant changes in HotmobSDK 4.0 is its have a new architecture to handle banner create, reuse and remove mechanism. Previously, HotmobSDK will not handle thus logic all the banner create, remove and destroy logic is rely of Affiliate. 

#### Native Video Ads 

New Advertising format will start support at this release, HotmobSDK 4.0. 
This Advertising format is using the Native element to create the video banner and instant video popup. Native element will improve the performance on process the video Ads. Previously, The instant video popup is using the Html in-line video tag to handle the video popup. The improvement of this release is using native element to create and control the video and html. 

Migration Procedure
---

#### Banner

Since this release HotmobSDK 4.0 changes the mechanism of create, reload, destroy is changed and now handle this few logic by HotmobManager. We recommend to follow these steps for the complete migration:

1.) Remove the old coding of create and destroy banner.  
2.) Update the code in Android Manifest (Please refer to [Getting Started](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Getting-Started))  
3.) Follow the [Integrating banner](https://github.com/hotmobmobile/hotmob-android-sdk/wiki/Integrating-Banner) to create banner.  

Other calling methods such as delegate functions are mostly the same as the HotmobSDK 3.0.

In case of Native video banner need some additional coding to handle auto play/pause function. Please find [Integrating Native Video Ads](https://github.com/hotmobmobile/hotmob-ios-sdk/wiki/Integrating-Native-Video-Ads) .

#### Popup

For the Popup , we also handle the reload and view transition logic in `HotmobManager`.You can find the [Integrating Popup](https://github.com/hotmobmobile/hotmob-ios-sdk/wiki/Integrating-Popup) to get new implementation method on HotmobSDK 4.0.

Other Function
---

Starting from HotmobSDK 4.0, we start to serve a new advertising format `NativeVideoAds`. Since that some Application is already to have their Audio streaming function. In HotmobSDK 3.0, we are not provide the solution to fix the duplicate sound problem. At the new HotmobSDK 4.0 release we are provide the new delegate method to let application to know we are need to start using the audio function. 

```java
public void hotmobBannerIsReadyChangeSoundSettings(boolean isSoundEnable) {}
```

This is Callback method to let application know HotmobSDK is need to use audio function. On this time Affiliate should pause their Audio streaming.

