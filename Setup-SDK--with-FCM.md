Integrating the Blueshift Android SDK to your app is pretty simple and straightforward. All you need to do is to follow the steps given below one-by-one.

> Note: Please follow [this](https://github.com/blueshift-labs/Blueshift-Android-SDK/wiki/Setup-SDK-with-FCM-(v2.0.beta-and-above)) document if you're using v2.0.beta or above.

### 1. Add Firebase to Your App
Blueshift SDK uses FCM to deliver push messages to your app. Before starting the Blueshift Android SDK integration, you need to [Add Firebase to Your App](https://firebase.google.com/docs/android/setup).

### 2. Get the Blueshift Android SDK

#### 1. From jCenter ###
Update your `build.gradle` file with any one of the following two code snippets to get the SDK from jCenter.

```java
// #1

dependencies {
    // BlueShift SDK
    compile('com.blueshift:android-sdk:1.1.2.fcm') { transitive = true }
}
```

```java
// #2

dependencies {
    // for Android Advertising Id
    compile 'com.google.android.gms:play-services-ads:10.2.0'
    // for FCM Messaging
    compile 'com.google.firebase:firebase-messaging:10.2.0'
    // for JSON parsing
    compile 'com.google.code.gson:gson:2.6.1'
    // for annotations used (ex @NotNull)
    compile 'org.jetbrains:annotations:13.0'

    // BlueShift SDK
    compile 'com.blueshift:android-sdk:1.1.2.fcm'
}
```
#### 2. Using .AAR file ###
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
    // for FCM Messaging
    compile 'com.google.firebase:firebase-messaging:10.2.0'
    // for JSON parsing
    compile 'com.google.code.gson:gson:2.6.1'
    // for annotations used (ex @NotNull)
    compile 'org.jetbrains:annotations:13.0'

    // BlueShift SDK
    compile(name: 'blueshift-android-sdk-1.1.2.fcm', ext: 'aar')
}
```

#### 3. Add as module ###
The sdk can be integrated into your application using simple steps.
  1. Clone this project into your machine
  2. Add this project as a library module


### 3. Update AndroidManifest file
Add the following permissions to your `AndroidManifest.xml`

```xml
<uses-permission android:name="android.permission.INTERNET" />

<!-- For scheduling network operations effectively -->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<!-- For analytical purpose (optional) -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```
For SDK version `v1.1.2.fcm` and above, register the following services to do the FCM registration and Message handling by the SDK.

```xml
<service android:name="com.blueshift.fcm.BlueshiftMessagingService">
    <intent-filter>
        <action android:name="com.google.firebase.MESSAGING_EVENT" />
    </intent-filter>
</service>

<service android:name="com.blueshift.fcm.BlueshiftInstanceIdService">
    <intent-filter>
        <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
    </intent-filter>
</service>
```

Add the following block inside `<application>` tag to enable deep-linking from notification clicks.

```xml
<receiver android:name="com.blueshift.rich_push.RichPushActionReceiver">
    <!-- Important: Replace 'com.blueshift.sampleapp' with your app's package name -->
    <intent-filter>
        <action android:name="com.blueshift.sampleapp.ACTION_VIEW" />
        <action android:name="com.blueshift.sampleapp.ACTION_BUY" />
        <action android:name="com.blueshift.sampleapp.ACTION_OPEN_CART" />
        <action android:name="com.blueshift.sampleapp.ACTION_OPEN_OFFER_PAGE" />
        <action android:name="com.blueshift.sampleapp.ACTION_OPEN_APP" />

        <category android:name="com.blueshift.sampleapp" />
    </intent-filter>
</receiver>
```
To track installation referrer automatically, add the following lines inside your `<application>` tag.
```xml
<receiver
    android:name="com.blueshift.receiver.AppInstallReceiver"
    android:exported="true">
    <intent-filter>
        <action android:name="com.android.vending.INSTALL_REFERRER" />

        <data android:scheme="package" />
    </intent-filter>
</receiver>
```

### 4. Initialize the Blueshift SDK
To initialize the SDK, add the following code inside `onCreate()` of your `Application` file.

```java
Configuration configuration = new Configuration();

// == Mandatory Settings ==
configuration.setAppIcon(R.mipmap.ic_launcher);
configuration.setApiKey("YOUR_BLUESHIFT_API_KEY");

// == Deeplink (Optional) ==
configuration.setProductPage(ProductActivity.class);
configuration.setCartPage(CartActivity.class);
configuration.setOfferDisplayPage(OfferDisplayActivity.class);

// == Notification (Optional) ==
configuration.setLargeIconResId(R.drawable.notification_big_icon);
configuration.setSmallIconResId(R.drawable.notification_small_icon);
int color = ContextCompat.getColor(getApplicationContext(), R.color.notification_color);
configuration.setNotificationColor(color);
configuration.setDialogTheme(R.style.dialog_theme); // for dialog type notifications

// == Batched Events (Optional) ==
/*
 * This is the time interval used for batching events which are then sent to
 * Blueshift using the bulk events api call. It defaults to 30 min if not set.
 *
 * It is recommended to use one of the following for API < 19 devices.
 * AlarmManager.INTERVAL_FIFTEEN_MINUTES
 * AlarmManager.INTERVAL_HALF_HOUR
 * AlarmManager.INTERVAL_HOUR
 * AlarmManager.INTERVAL_HALF_DAY
 * AlarmManager.INTERVAL_DAY
 */
configuration.setBatchInterval(timeInMilliSeconds);             

Blueshift.getInstance(this).initialize(configuration);
```
Learn more about Batch and Real-time events [here](https://github.com/blueshift-labs/Blueshift-Android-SDK/wiki/Batch-&-Real-time-events)

## Setting user info ##


The `UserInfo` class helps sending the user related details to Blueshift. If the values are set after sign in, they will be used for building the events params for all events going forward. Here is an example of setting customer id and email after user sign in.

```java
// sign in complete
UserInfo userInfo = UserInfo.getInstance(this);
userInfo.setRetailerCustomerId(retailerCustomerId);
userInfo.setEmail(email);
// It is important to save the instance once an updation is made on UserInfo
userInfo.save(context);
```
## Proguard Rules
Add the following lines to your `proguard-rules.pro` file to exclude the Blueshift Android SDK

```java
-keep class com.blueshift.** { *; }
-dontwarn com.blueshift.**
```

That's it! You are all set to start using the sdk!

Next step is to start [Tracking Events](https://github.com/blueshift-labs/Blueshift-Android-SDK/wiki/Tracking-Events)