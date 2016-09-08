The SDK supports rendering of rich push notifications.

The hosp app is allowed to override the notification framework to have their own implementation.

The developers can do it in two different ways.

###1. Override the SDK's notification receiver.###

###2. Override the actions taken by SDK and implement custom actions.###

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
public class SamplePushReceiver extends RichPushActionReceiver {

    @Override
    public void displayCartPage(Context context, Message message) {
        super.displayCartPage(context, message);
    }

    @Override
    public void displayProductPage(Context context, Message message) {
        super.displayProductPage(context, message);
    }

    @Override
    public void displayOfferDisplayPage(Context context, Message message) {
        super.displayOfferDisplayPage(context, message);
    }

    @Override
    public void openApp(Context context, Message message) {
        super.openApp(context, message);
    }
}
```
