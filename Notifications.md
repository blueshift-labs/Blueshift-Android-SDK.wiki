The SDK supports rendering of rich push notifications.

The host app is allowed to override the notification framework to have their own implementation.

The developers can do it in two different ways. But please not that it is important to call the [notification events] (https://github.com/blueshift-labs/Blueshift-Android-SDK/wiki/Events-tracked-by-SDK#notification-tracking-events) properly when developer's override the notification framework.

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

**Note: This will disable dialog notification rendering**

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

**Note: Do not override `onReceive()` method.**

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
