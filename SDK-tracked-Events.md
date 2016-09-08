There are some events the sdk tracks inside in it. Such as App open, App install, Notification tracking etc.

## Install tracking ##

This event is called by the sdk to send the referrer details received when the app is installed.

```java
Blueshift.getInstance(context).trackAppInstall(referrerUrl, true);
```

## App open ##

This event is called when the initialization() method is called. This happens each time we start the app.

```java
Blueshift.getInstance(context).trackAppOpen(true);
```

If the user want to call this event with some additional parameter, they can do it by calling the following method.

Note: In this case the event will be triggered twice as we have it being called inside sdk

```java
HashMap<String, Object> additionalParams = new HashMap<>();
/** fill values inside additionalParams **/

Blueshift.getInstance(context).trackAppOpen(additionalParams, canBatchThisEvent);
```

## Notification tracking events ##

The developer will need to implement these event tracking when they are overriding the sdk's notification framework to have their own notifications implementation.

### 1. Notification View ###

Called when a push message is received and a notification is displayed to the user.

```java
Blueshift.getInstance(context).trackNotificationView(notificationId, true);
```

### 2. Notification Click ###

Called when the user clicks on the notification or any button on the notification.

```java
Blueshift.getInstance(context).trackNotificationClick(notificationId, true);
```

### 3. Notification - App Open ###

Called when a page from the app is opened when user clicks on the notification.

```java
Blueshift.getInstance(context).trackNotificationPageOpen(notificationId, true);
```
