> Note: This change requires SDK version 1.1.2.fcm or above

The client app can override the messaging framework of Blueshift Android SDK.

### BlueshiftInstanceIdService

Following steps will help you override the Blueshift's implementation of FCM Instance Id Service.

1. Extend the class `BlueshiftInstanceIdService` to get notified when the FCM token gets refreshed.

```java
public class YourInstanceIdService extends BlueshiftInstanceIdService {

  @Override
  public void onTokenRefresh() {
    super.onTokenRefresh(); // this is required.

    String newToken = FirebaseInstanceId.getInstance().getToken();
    // use the newToken as require.
  }
}
```

2. Register the service inside `AndroidManifest.xml`

```xml
<service
    android:name="your.package.name.YourInstanceIdService">
    <intent-filter>
        <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
    </intent-filter>
</service>

```