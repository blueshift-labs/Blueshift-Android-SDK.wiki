> ## ⚠️ This Wiki is deprecated.
> Please refer the [official documentation](https://developer.blueshift.com/docs/about-blueshifts-android-sdk).

## Blueshift-Android-SDK ##

Blueshift recently launched its mobile SDK to make it easier for marketers to integrate their mobile app with Blueshift’s near real-time event processing platform and send personalized rich push notifications to their customers. 

The current version of the SDK supports the following features:

1. Native ability to render push notifications. The SDK currently supports the following formats:
   * Banner and lock screen push notifications for Android and iOS
   * Image based push notifications for Android
   * Interactive push notifications - Include to call to actions buttons right within your push notifications
   * Alert box notifications for Android and iOS (coming soon)
   * Send rich push notifications with custom landing pages, images etc. 
2. Ability to send custom JSON directly to your app. 
3. Comprehensive Stats on Push Campaigns - Measure deliverability/views, clicks, orders and revenue for push campaigns.
4. Track daily uninstalls by running pre-configured silent push campaigns.
5. Ready integration for basic events like Identity, Product View, Add to Cart, Checkout, Purchase, App Install 
6. Easy single method integration to send custom events relevant to your app
7. Native support to send to events real-time or in batches
8. Sync sending of batch events with Android Alarm manager to ensure optimal battery and network consumption by your app (Available only for Android)



## Integration ##

### 1. From jCenter ###
Update your `build.gradle` file with any one of the following two code snippets to get the SDK from jCenter.

#### 1.
```java
dependencies {
    // BlueShift SDK
    compile('com.blueshift:android-sdk:1.1.1') { transitive = true }
}
```
#### 2.
```java
dependencies {
    // for Android Advertising Id
    compile 'com.google.android.gms:play-services-ads:10.2.0'
    // for JSON parsing
    compile 'com.google.code.gson:gson:2.6.1'
    // for annotations used (ex @NotNull)
    compile 'org.jetbrains:annotations:13.0'

    // BlueShift SDK
    compile 'com.blueshift:android-sdk:1.1.1'
}
```
### 2. Using .AAR file ###
  1. Download the latest version of `blueshift-android-sdk` file from [here](https://github.com/blueshift-labs/Blueshift-Android-SDK/releases)
  2. Add it into your `/libs` folder.
  3. Modify your `build.gradle` file to contain following code.

```java
repositories {
    flatDir {
        dirs 'libs'
    }
}

dependencies {
    // for Android Advertising Id
    compile 'com.google.android.gms:play-services-ads:10.2.0'
    // for JSON parsing
    compile 'com.google.code.gson:gson:2.6.1'
    // for annotations used (ex @NotNull)
    compile 'org.jetbrains:annotations:13.0'

    // BlueShift SDK
    compile(name: 'blueshift-android-sdk-1.1.1', ext: 'aar')
}
```

### 3. Add as module ###
The sdk can be integrated into your application using simple steps.
  1. Clone this project into your machine
  2. Add this project as a library module


Next [Setup-SDK](https://github.com/blueshift-labs/Blueshift-Android-SDK/wiki/Setup-SDK)