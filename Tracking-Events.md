##Tracking Events##

The SDK allows the client app to track predefined and user defined events and send to blueshift.

We have methods to track predefined set of events. The developer needs to just call them with requires arguments and it is done.


##Event tracking APIs##

### 1. Custom Events ###

The `trackEvent()` method helps the developer to track custom events created by them with custom attributes.

```java
HashMap<String, Object> params = new HashMap<>();
params.put("name", "Ross Geller");
params.put("profession", "paleontologist");
//..add more values if required..//

Blueshift.getInstance(mContext).trackEvent("contact_info", params, true);
```

### 2. Track Screen View ###

You may call the `trackScreenView()` method to send page_load event. The method has two implementations, one to take the instance of activity and the other one to take a custom screen name set by the developer.

```java
// with instance of activity
Blueshift.getInstance(mContext).trackScreenView(this, true);

// with custom screen name
Blueshift.getInstance(mContext).trackScreenView("product page", true);
```