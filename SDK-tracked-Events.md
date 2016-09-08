There are some events the sdk tracks inside in it. Such as App open, App install, Notification tracking etc.

# Notification tracking events #

The developer will need to implement these event tracking when they are overriding the sdk's notification framework to have their own notifications implementation.

## 1. Notification View ##

Called when a push message is received and a notification is displayed to the user.

```java
Blueshift.getInstance(context).trackNotificationView(notificationId, true);
```

## 2. Notification Click ##

Called when the user clicks on the notification or any button on the notification.

```java
Blueshift.getInstance(context).trackNotificationClick(notificationId, true);
```

## 3. Notification - App Open ##

Called when a page from the app is opened when user clicks on the notification.

```java
Blueshift.getInstance(context).trackNotificationPageOpen(notificationId, true);
```
