Follow the steps to setup the Android SDK.

## Permissions required ##

Add the following permissions to your `AndroidManifest.xml`

```xml
<!-- For GCM notification -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />

<!-- Important: Replace 'com.blueshift.sampleapp' with your app's package name -->
<permission
    android:name="com.blueshift.sampleapp.permission.C2D_MESSAGE"
    android:protectionLevel="signature" />

<!-- Important: Replace 'com.blueshift.sampleapp' with your app's package name -->
<uses-permission android:name="com.blueshift.sampleapp.permission.C2D_MESSAGE" />

<!-- For downloading and reading images shown in notification -->
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />

<!-- For scheduling network operations effectively -->
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

<!-- For analytical purpose -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

## Rich push notification ##

Add the following block inside `<application>` tag. This part ensures that your application can receive GCM push notifications.

```xml
<receiver
    android:name="com.blueshift.gcm.GCMBroadcastReceiver"
    android:permission="com.google.android.c2dm.permission.SEND">
    <intent-filter>
        <action android:name="com.google.android.c2dm.intent.RECEIVE" />
        <action android:name="com.google.android.c2dm.intent.REGISTRATION" />

        <!-- Important: Replace 'com.blueshift.sampleapp' with your app's package name -->
        <category android:name="com.blueshift.sampleapp" />
    </intent-filter>
</receiver>

<service android:name="com.blueshift.gcm.GCMIntentService" />

<!-- Important: Replace 'com.blueshift.sampleapp' with your app's package name -->
<receiver android:name="com.blueshift.rich_push.RichPushBroadcastReceiver">
    <intent-filter>
        <action android:name="com.blueshift.sampleapp.RICH_PUSH_RECEIVED" />

        <category android:name="com.blueshift.sampleapp" />
    </intent-filter>
</receiver>

<meta-data
    android:name="com.blueshift.gcm_sender_id"
    android:value="id:YOUR_GCM_SENDER_ID" />
```

Add the following block inside `<application>` tag to enable deeplinking from notification to product/cart/offer pages.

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

## Initializing SDK ##

To initialize the SDK, add the following code inside `onCreate()` of your `Application` file.

```java
Configuration configuration = new Configuration();
configuration.setAppIcon(R.mipmap.ic_launcher);                 // provide app icon resource id

// For deep-linking from notifications
configuration.setProductPage(ProductActivity.class);            // provide product activity class
configuration.setCartPage(CartActivity.class);                  // provide cart activity class
configuration.setOfferDisplayPage(OfferDisplayActivity.class);  // provide offers activity class

// This is the time interval used for batching events which are then sent to Blueshift using the bulk events api call. It defaults to 30 min if not set.
// It is recommended to use one of the following for API < 19 devices.
// AlarmManager.INTERVAL_FIFTEEN_MINUTES
// AlarmManager.INTERVAL_HALF_HOUR
// AlarmManager.INTERVAL_HOUR
// AlarmManager.INTERVAL_HALF_DAY
// AlarmManager.INTERVAL_DAY
configuration.setBatchInterval(timeInMilliSeconds);             

configuration.setApiKey("YOUR_BLUESHIFT_API_KEY");

Blueshift.getInstance(this).initialize(configuration);
```

<a name="set_user_info"></a>
## Setting user info ##

The `UserInfo` class helps sending the user related details to Blueshift. If the values are set after sign in, then they will be used for building the events params next time onwards. Here is an example of setting retailer customer id and email after user sign in.

```java
// sign in complete
UserInfo userInfo = UserInfo.getInstance(this);
userInfo.setRetailerCustomerId(retailerCustomerId);
userInfo.setEmail(email);
// It is important to save the instance once an updation is made on UserInfo
userInfo.save(context);
```

That's it! You are all set to start using the sdk!

Next step is to start [tracking events!] (https://github.com/blueshift-labs/Blueshift-Android-SDK/wiki/Tracking-Events)