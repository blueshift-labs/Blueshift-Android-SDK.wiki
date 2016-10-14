The SDK supports rendering of simple, interactive and rich push notifications. The push notification framework supports images, custom landing pages and call to action buttons (view/buy). In addition, it also supports alert box notifications. 

The application can override this notification framework by implementing its own notification rendering methods. If the application override the framework, it is important to call/implement the [notification events] (https://github.com/blueshift-labs/Blueshift-Android-SDK/wiki/Events-tracked-by-SDK#notification-tracking-events) to ensure accurate reporting. Below is an overview of the methods the application should override to implement its own notification framework. 

###1. Override Notification Receiver ###

Change the receiver for rich push messages with your receiver name in `AndroidManifest.xml`

```xml
<!-- Important: Replace 'com.blueshift.sampleapp' with your app's package name -->
<receiver android:name="YOUR_RECEIVER_NAME">
    <intent-filter>
        <action android:name="com.blueshift.sampleapp.RICH_PUSH_RECEIVED" />

        <category android:name="com.blueshift.sampleapp" />
    </intent-filter>
</receiver>
```

Now implement your logic inside onReceive of this custom receiver.

```java
public class CustomPushReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        /** implement your logic here **/
    }
}
```

> **Note:** This will disable dialog notification rendering

###2. Override Notification Action Receiver ###

Change the receiver for push message actions in `AndroidManifest.xml`

```xml
<receiver android:name="YOUR_RECEIVER_NAME">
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

Subclass the `RichPushActionReceiver` and implement the following methods.

> **Note:** Do not override `onReceive()` method.

```java
public class CustomActionReceiver extends RichPushActionReceiver {

    @Override
    public void displayCartPage(Context context, Message message) {
        /** implement your action here **/
    }

    @Override
    public void displayProductPage(Context context, Message message) {
        /** implement your action here **/
    }

    @Override
    public void displayOfferDisplayPage(Context context, Message message) {
        /** implement your action here **/
    }

    @Override
    public void openApp(Context context, Message message) {
        /** implement your action here **/
    }
}
```
