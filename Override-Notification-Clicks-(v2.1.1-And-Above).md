Android Q doesn't allow us to start an activity from background if certain [conditions](https://developer.android.com/guide/components/activities/background-starts#exceptions) are not met.

We have redesigned the SDK to bring the flexibility of overriding the click on notification in the following way.

1. Override `BlueshiftNotificationEventsActivity`
```java
public class NotificationActivity extends BlueshiftNotificationEventsActivity {

    @Override
    protected void processAction(String action, Bundle extraBundle) {
        // implement your code here by processing the 'action' and 'extraBundle'
    }
}
```

2. Register `BlueshiftNotificationEventsActivity` inside `AndroidManifest.xml`
```xml
<activity android:name=".YourActivity">
     <intent-filter>
     <action android:name="com.blueshift.NOTIFICATION_CLICK_EVENT"/>
     </intent-filter>
</activity>
```

> Note: You can read about the old method [here]().