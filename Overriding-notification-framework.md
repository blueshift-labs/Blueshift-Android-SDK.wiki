If you have your own notification implementation with custom payload, you can incorporate that inside the Blueshift's notification rendering framework.

There are two ways to do it.

## 1. Implement receiver to catch non-blueshift pushes

When the `RichPushBroadcastReceiver` gets a push without 'message' key in it, it will send a broadcast with the entire push payload. We can implement a receiver to receiver this kind of broadcast. In this way, blueshift's framework will render all the push messages coming from blueshift and rest of the payload we will get in our new receiver. Following are the steps to implement this new receiver.

1. Create Broadcast Receiver

```java
public class AppNotificationsReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        // implement notification rendering according to your app
    }
}
```

2. Register in AndroidManifest.xml

```xml
<receiver android:name=".AppNotificationsReceiver">
    <intent-filter>
        <action android:name="com.blueshift.sampleapp.ACTION_PUSH_RECEIVED"/>
    </intent-filter>
</receiver>
```
> Note: Replace `com.blueshift.sampleapp` with your package name.

## 2. Implement your own push receiver