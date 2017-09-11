The Blueshift Android SDK uses the GCM library version, that uses the broadcast method. When used with Intent Service method, the GCM token received by the SDK might get invalidated due to some internal reasons. This may lead to deliverability issues for push messages. If the client app has a GCM implementation, we recommend you to use that alongside with the Blueshift Android SDK to get better results. Following guide will help you to achieve the same.

## 1. GCM Registration

Get the updated GCM token from the `InstanceID` class and set it inside Blueshift Android SDK. You need to do this in the following three cases.

1. When Blueshift Android SDK is initialized
2. When the GCM registration is complete
2. When the GCM token is refreshed

Following code snippet can be used in all above cases to set the GCM token inside Blueshift Android SDK.

```java
// Following lines should not be called from main thread.
InstanceID instanceID = InstanceID.getInstance(this);
String token = instanceID.getToken(getString(R.string.gcm_defaultSenderId), GoogleCloudMessaging.INSTANCE_ID_SCOPE, null);

Blueshift.getInstance(this).updateDeviceToken(token);
```

## 2. Rendering Notifications

Blueshift Android SDK's `RichPushBroadcastReceiver` class is responsible for receiving the push message and rendering the notification. To make use of this class you can send a broadcast with the notification payload to this class from your `GcmListenerService.onMessageReceived` method.

> Note: Use this method only if Blueshift Android SDK is not rendering the push message.

```java
@Override
public void onMessageReceived(String from, Bundle data) {
    String action = getPackageName() + ".RICH_PUSH_RECEIVED";
    Intent intent = new Intent(action);
    intent.puExtras(data);
    
    sendBroadcast(intent);
}
```