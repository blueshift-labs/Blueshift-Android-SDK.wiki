To check if the bundle has notification payload from Blueshift, the developer can use the following snippet in their MAIN activity.

You could use the code inside either `onCreate()` or `onNewIntent()` - in case if your Activity is declared `singleInstance`


```java
import com.blueshift.rich_push.Message;

/* ... */

Bundle bundle = getIntent().getExtras();
Object message = bundle.getSerializable(RichPushConstants.EXTRA_MESSAGE);
if (message instanceof Message) {
    // we have Message object of Blueshift SDK in bundle
}
```

If you have your own implementation of things and just want to know if the bundle has payload from Blueshift, you may use the following method.

```java
private boolean containsBsftPayload(Bundle bundle) {
    boolean result = false;

    if (bundle != null && bundle.containsKey(RichPushConstants.EXTRA_MESSAGE)) {
        Object message = bundle.getSerializable(RichPushConstants.EXTRA_MESSAGE);
        result = message instanceof Message;
    }

    return result;
}
```