The SDK has 3 different APIs to fetch live content from the Blueshift server. We need to provide a slot name (ex: Editors_Picks_Json) with the API to get the corresponding content.

Following are the sample codes for using the live content API from Blueshift Android SDK.

```java
Blueshift
        .getInstance(context)
        .getLiveContentByEmail(slotName, new LiveContentCallback() {
            @Override
            public void onReceive(String response) {
                // deal with the response
            }
        });

Blueshift
        .getInstance(context)
        .getLiveContentByCustomerId(slotName, new LiveContentCallback() {
            @Override
            public void onReceive(String response) {
                // deal with the response
            }
        });

Blueshift
        .getInstance(context)
        .getLiveContentByDeviceId(slotName, new LiveContentCallback() {
            @Override
            public void onReceive(String response) {
                // deal with the response
            }
        });
```