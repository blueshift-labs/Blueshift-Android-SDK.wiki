> This change requires SDK version 1.1.2.fcm or above

The client app can override the messaging framework of Blueshift Android SDK.

To get the new token when it gets refreshed by FCM SDK, you can override the class `BlueshiftInstanceIdService`.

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

When you override this service, you should also mention this in you `AndroidManifest.xml`

```xml
<service
    android:name="your.package.name.YourInstanceIdService">
    <intent-filter>
        <action android:name="com.google.firebase.INSTANCE_ID_EVENT"/>
    </intent-filter>
</service>

```